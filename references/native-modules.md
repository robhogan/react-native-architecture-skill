# Native modules: TurboModules and bridging

This reference covers how JavaScript finds a native module; how modules are created, cached, called and torn down; the C++, Objective-C and Java bindings and the threads their methods run on; `react/bridging` and the handles that hold JS values in native code; module events and platform state; and the legacy module interop. Paths are relative to `packages/react-native/`; `nativemodule/` abbreviates `ReactCommon/react/nativemodule/`, `bridging/` abbreviates `ReactCommon/react/bridging/`, and `jni/` abbreviates `ReactAndroid/src/main/jni/react/`. Neighbors: `codegen.md` (specs, generated code, spec evolution, the compatibility check), `runtime.md` (instance construction, `CallInvoker` and the executors, teardown order), `event-loop.md` (tasks, synchronous runtime borrowing), `apple.md` (the `RCTBridgeModule` surface, main-thread rules, Swift), `android.md` (packages, queue threads, JNI) and `web-apis.md` (what core's C++ modules implement).

A native module is a C++ `jsi::HostObject` (`TurboModule`) that JS looks up by name, created on first lookup and kept for the life of the React instance. Three ideas explain most of the design:

1. **A call is a synchronous host-function call on the thread that holds the runtime.** Asynchrony is a property of a method's return kind and its platform, decided in the C++ glue, not of a transport. Nothing is batched or serialized to a wire format between JS and native, though the platform bindings deep-copy object and array arguments into native containers (`NSDictionary`, `folly::dynamic`) on every call.
2. **JSI values stay on the thread that holds the runtime, and native code never strongly retains JS memory it cannot release safely.** Arguments are converted before dispatch and results after; anything native keeps past a call (a callback, a promise, an emitter) is a weak handle to a holder rooted in the runtime, released on the JS thread.
3. **The spec is the contract.** One typed spec generates a C++ method map plus a native interface per language (`codegen.md`), checked at compile time where the language allows. At runtime a binary answers only for the spec it was built with.

## The pipeline

```
Native*.js spec ── TurboModuleRegistry.get / getEnforcing          Libraries/TurboModule/TurboModuleRegistry.js
        │            (NativeModules is the same proxy)            Libraries/BatchedBridge/NativeModules.js
        ▼
global.nativeModuleProxy ─ BridgelessNativeModuleProxy: turbo binding, then legacy binding
        │                                                          nativemodule/core/ReactCommon/TurboModuleBinding.cpp
        ▼
TurboModuleBinding::getModule ── provider(runtime, name) ──► platform manager (cache by name)
        │   iOS:      RCTTurboModuleManager provideTurboModule:runtime: / provideLegacyModule:
        │   Android:  TurboModuleManager.cpp getTurboModule / getLegacyModule (+ TurboModuleManager.kt)
        │   C++ host: ReactCxxTurboModuleProvider (no cache)
        ▼
jsRepresentation = {} with __proto__ = HostObject(shared_ptr<TurboModule>)
        │  miss on {} ─► TurboModule::get ─► create() ─► methodMap_ / eventEmitterMap_ ─► cached on {}
        ▼
MethodMetadata.invoker (codegen'd)
   C++:  bridging::callFromJs ─► T::method(rt, …)                      inline
   ObjC: ObjCTurboModule::invokeObjCMethod ─► NSInvocation           inline, or NativeMethodCallInvoker ─► method queue
   Java: JavaTurboModule::invokeJavaMethod ─► JNI                    inline, or NativeMethodCallInvoker ─► mqt_v_native
        │
        ▼  results, callbacks, promise settlement, events
CallInvoker (jsInvoker) ─► RuntimeScheduler task on the JS thread    (runtime.md)
```

## Lookup

### From JS

- `TurboModuleRegistry.get(name)` returns the module or `null`; `getEnforcing(name)` throws "Verify that a module by this name is registered in the native binary". Codegen takes the module name from that call, so the string is the registration key on every platform; a name ending in `Cxx` makes codegen emit only the C++ base (`codegen.md`).
- `TurboModuleBinding::install` defines one read-only global, `nativeModuleProxy`, and `NativeModules` is that proxy, so `TurboModuleRegistry` and `NativeModules.Foo` reach the same lookup: the TurboModule binding, then the legacy interop binding if one is installed, else `null`. The proxy answers `__esModule` with `false` so a failure surfaces at the real lookup, throws on writes, and lists no properties, so `NativeModules` can't be enumerated.
- `global.__turboModuleProxy`, which `TurboModuleRegistry.js` still tries first, exists only without `RN$Bridgeless`, which every host defines (in `ReactInstance`).

### Per host

The binding calls its provider on every JS lookup; each provider answers from its own cache or creates the module, and returns null to fall through:

- **iOS**, `RCTTurboModuleManager provideTurboModule:runtime:` (`nativemodule/core/platform/ios/ReactCommon/RCTTurboModuleManager.mm`): its cache; the delegate's `getTurboModule:jsInvoker:` (pure C++ modules, including `DefaultTurboModules`); `globalExportedCxxTurboModuleMap()`; the delegate's `getModuleProvider:`, backed by codegen's `RCTModuleProviders` map, whose entry is a C++ module provider or an ObjC TurboModule class; then class lookup (`getModuleClassFromName:`, then `NSClassFromString` with and without the `RCT` prefix, then the `RCT_EXPORT_MODULE` names of `+load`-registered classes unless `RCT_REMOVE_LEGACY_MODULE_INTEROP` is defined). An ObjC module becomes a TurboModule through its own `getTurboModule:`, which returns its codegen'd `Native*SpecJSI`.
- **Android**, `TurboModuleManager::getTurboModule` (`jni/turbomodule/ReactCommon/TurboModuleManager.cpp`): its cache; the delegate's C++ `getTurboModule` (in `DefaultTurboModuleManagerDelegate`: each `CxxReactPackage`, the app's `cxxModuleProvider` from `OnLoad.cpp`, then `DefaultTurboModules`); `globalExportedCxxTurboModuleMap()`; then a Java instance from the packages (`BaseReactPackage.getModule`, `android.md`), wrapped by the codegen'd JNI `*_ModuleProvider`. A Java module therefore needs both registrations, and its `ReactModuleInfo.isTurboModule` must match its class: the TurboModule path takes only `true` with a `TurboModule` instance, the interop path only the opposite. A Java instance with no JNI wrapper is cached as a miss. When two packages register one name, the earlier package wins unless the later one's `ReactModuleInfo` sets `canOverrideExistingModule`.
- **C++-only host**, `ReactCxxPlatform/react/runtime/ReactHost.cpp`, which Fantom runs on: one provider, `ReactCxxTurboModuleProvider`, trying the host's `TurboModuleProvider` list, its own core modules and `DefaultTurboModules`, with no interop binding and no cache, so each proxy lookup creates a new instance. Spec files look up once at module scope, which hides this.

Native code reaches other modules through `RCTModuleRegistry` and `ReactContext.getNativeModule`, which return platform instances only: a pure C++ module has no ObjC or Java instance, so only JS can look it up.

**Design rule:** A host or delegate that supplies modules caches them by name for the instance's lifetime: `TurboModuleBinding` calls the provider on every lookup and caches nothing itself.

### What is lazy, and what is not

Every module is created on its first lookup, by the thread that looks it up (normally the JS thread), and each method's function on its first access (`TurboModule::create`). Codegen supplies the method map, so apart from the interop layer nothing is reflected over at startup. Most spec files call `getEnforcing` at module scope, so a module is created when its spec file is evaluated, and how late that is depends on JS evaluation order (`public-api.md`); `NativeDOM.js` calls `get` so that it fails only when used.

What creates modules early:

- **Android `@ReactModule(needsEagerInit = true)`:** `ReactInstance.initializeEagerTurboModules()` creates the listed TurboModules on `mqt_v_native`, in parallel with bundle loading.
- **iOS `unstableRequiresMainQueueSetup`** (`codegenConfig.ios.modules`; core lists six): `RCTInstance` creates these on main at startup, and the JS thread waits for them before evaluating the bundle, so that UIKit state is captured before any JS runs, at a cost Ramanpreet Nara named: "All react native surfaces will pay the cost of one surface introducing a main queue module" (`061174c150a`).
- **iOS `+requiresMainQueueSetup`** returning `YES` keeps creation lazy but runs it on main through `RCTUnsafeExecuteOnMainQueueSync`, blocking the looking-up thread. Without the method, `_requiresMainQueueSetup:` still infers `YES` from a custom `init` or a `constantsToExport` override, behavior kept from the bridge and marked for removal.
- **iOS module providers:** codegen's map (`scripts/codegen/templates/RCTModuleProvidersMM.template`) instantiates every class it names, once per process, at the first provider request, on the JS thread. For an ObjC TurboModule that instance serves only as a class reference, so `init` runs at least twice, first on the JS thread whatever `requiresMainQueueSetup` says.
- **Interop:** the iOS class scan and the up-front instances in "The legacy module interop".

**Design rule:** A new module is lazy, with an `init` that is cheap, idempotent and free of UIKit, and an explicit `requiresMainQueueSetup` on iOS. Make a module eager only with a measured reason, and capture main-thread state at main-queue setup into storage the JS thread can read: `RCTDeviceInfo` keeps its constants in an atomic property that the synchronous `getConstants` reads on the JS thread while main rewrites it.

### Caching, identity and concurrency

- One instance per name per React instance, living until teardown; a reload creates new ones. There is no per-module lifetime control.
- Creation is once-only across threads: a `ModuleHolder` (mutex and condition variable in `RCTTurboModuleManager.mm`, monitor in `TurboModuleManager.kt`) lets the first thread create the module and makes the others wait, with no timeout. The C++ caches (`_turboModuleCache`, `turboModuleCache_`) take no lock, because only the thread holding the runtime touches them (`TurboModuleBinding.h`).
- `TurboModuleBinding::getModule` returns a plain object whose `__proto__` is the module's HostObject. `TurboModule::get` caches every property that `create` returns on that object, so each method costs one host lookup per instance, and the module refers to the object through a `jsi::WeakObject`, so native code never keeps it alive. Misses are not cached ("to allow for methodMap_ to dynamically be extended"), and a missing property is `undefined`, letting JS decide whether a method is optional, for example one that only one platform implements (`45288a0f639`).

**Design rule:** Customize property lookup by overriding `create`, never `get`. `get` is the caching layer; its comment says it will become `final`, but nothing enforces that.

### Teardown

- **iOS:** `RCTInstance invalidate` hops to the JS thread, where `RCTTurboModuleManager invalidate` refuses new creations, waits for in-flight ones, runs each `RCTInvalidating` module's `invalidate` on its method queue (inline for `RCTJSThread`), waits up to 10 seconds for them and clears its caches, before the instance and its JS thread go.
- **Android:** `ReactInstance.destroy()` runs on the `ReactHost` executor and quits and joins `mqt_v_js` and `mqt_v_native` first, dropping queued work, so each module's `invalidate()` runs on that executor after both threads have stopped.
- **JS values:** `~TurboModuleBinding` clears the runtime's `LongLivedObjectCollection`. The `nativeModuleProxy` HostObject owns the binding, so this runs while the runtime destroys its objects, which `jsi.h` permits for a managed HostObject's destructor.
- **Destructors:** a module is a HostObject, so its destructor can run on any thread (`runtime.md`, JSI). `~JavaTurboModule` therefore posts the release of its JNI global reference to the native-modules thread.
- **Hooks:** Android `TurboModule.initialize()` and `invalidate()`; iOS `RCTInitializing` and `RCTInvalidating`. A pure C++ module has only its destructor, and nothing tells it sooner that teardown has begun: iOS invalidates only ObjC modules before clearing `_turboModuleCache`, Android resets the C++ `TurboModuleManager` without calling into C++ modules, and the C++ host keeps no cache. So the module normally dies as the runtime finalizes its host object: on the JS thread on iOS, on the `ReactHost` executor after both queue threads have quit on Android, and on the caller of `destroyReactInstance` on the C++ host. That destructor runs inside the GC, where `jsi.h` asks destructors to avoid anything expensive, and it releases a JSI value of the module's own (`jsRepresentation_`), so the module must not outlive its runtime.

**Design rule:** Release what async methods use in `invalidate`, which no async call outlives: on iOS it is queued behind them on the method queue, and on Android the queue threads have already stopped. Assume a destructor runs on any thread, and hand thread-bound releases (the JVM, UIKit) to their owner, as `~JavaTurboModule` does. A C++ module that starts a thread gives it only what it may own: its `AsyncCallback` and a shared stop flag, as `NativeCxxModuleExample::processAsyncBuffer` hands its thread only the promise and the buffer. Never give it the module, not even a weak reference locked per call. The destructor sets the flag and joins, so the thread must wake at once and reach JS only asynchronously.

## Calls: semantics and threads

| Return kind | Pure C++ module | ObjC module (`ObjCTurboModule`) | Java module (`JavaTurboModule`) |
|---|---|---|---|
| A value (sync) | inline | inline (`NativeMethodCallInvoker::invokeSync`) | inline (direct JNI call) |
| `void` | inline | async on the module's method queue | async on `mqt_v_native` |
| `Promise` | inline; the module settles an `AsyncPromise` from any thread | async on the method queue; settled from any thread | async on `mqt_v_native`; settled from any thread |
| `getConstants` | an ordinary sync method | sync | sync (special-cased) |

- **"Inline" means on whichever thread holds the runtime.** During a synchronous borrow (`executeNowOnTheSameThread`, behind synchronous event dispatch and `CallInvoker::invokeSync`; `event-loop.md`), JS, and so every sync method, runs on the borrowing thread, usually the UI thread (`LongLivedObject.h`).
- **Only platform `void` and `Promise` methods are async** (`ObjCTurboModule::isMethodSync`, `isSyncMethod` in `JavaTurboModule.cpp`). Pure C++ methods run inline whatever they return, and asynchrony is the module's own business (`AsyncPromise`, `AsyncCallback`, its own thread). A `void` platform method is fire-and-forget.
- **iOS method queues:** a module's `methodQueue` if it returns one, else one serial queue that every module shares (`com.meta.react.turbomodulemanager.queue`), chosen for "parity with android's queue model" and to stop creating a queue per module (`a337fcac5ff`). A dozen core modules (`RCTDeviceInfo`, `RCTAppearance`, `RCTLinkingManager` and others) still return the main queue, so their async methods run on main. A module whose `methodQueue` is `RCTJSThread` runs every method inline, `void` and `Promise` included.
- **Sync methods ignore `methodQueue`:** "Any method marked as sync should be invoked synchronously from the JS thread" (Pieter De Baets, PR #46344). A method that needs main dispatches inside itself, synchronously only through `RCTUnsafeExecuteOnMainQueueSync` (`apple.md`). The interop invoker is the exception: it runs `getConstants` on main for modules that require main-queue setup.
- **Android has no per-module queue:** every async method of every module runs on `mqt_v_native` (`BridgelessNativeMethodCallInvoker`), so there, as on iOS's shared queue, one slow method delays every module's async calls.
- **Conversion stays on the JS thread:** arguments are converted before dispatch and results after, since "only the objc class methods need to be executed on the right queue" (`29613a03642`). An async call captures native values only: Android promotes JNI local references to global ones, and both platforms copy JS-heap `ArrayBuffer` bytes. A sync call may lend the bytes instead; Android revokes the loan when the call returns, and iOS marks the buffer `isOwningBytes == NO` and relies on the module to copy what it keeps.
- **Two invokers, two directions:** `CallInvoker` (`jsInvoker`) carries native → JS work (`runtime.md`); `NativeMethodCallInvoker` carries JS → native calls, with the method name so the iOS interop invoker can pick out `getConstants`.

**Design rule:** Write each method for the thread its return kind gives it. A sync method blocks the JS thread, and the UI thread during a borrow: keep it short, and assert runtime access rather than thread identity. Slow work belongs in a `Promise` method that dispatches to the module's own queue or thread, not the shared queue or `mqt_v_native`, and main-thread work is dispatched inside the method, not by returning the main queue from `methodQueue`.

### Exceptions

- **Sync:** the native exception becomes a JS error thrown at the call site, with the native one under `cause` (`convertNSExceptionToJSError`, `convertThrowableToJSError`). A C++ method's exception propagates the same way, `void` included.
- **iOS async and `void`:** the `NSException` is rethrown on the method queue, uncaught, so the process crashes, with `<module>.<method>` added to its reason. Converting it there touches the runtime off its thread, and the JS caller has already returned. A `Promise` method of an `RCTJSThread` module runs inside the promise executor, so there the converted error rejects the promise.
- **Android async:** a `Promise` method's exception rejects its promise, with the JS call stack attached under `traceTurboModulePromiseRejectionsOnAndroid`. A `void` method's exception reaches the native-modules queue's handler, `ReactHostImpl.handleHostException`, which crashes a release app under the default host delegate (`runtime.md`, "JS errors").

**Design rule:** An async platform method reports failure through its promise or callback, never by throwing: on iOS a throw crashes the app, and on Android a `void` method's throw crashes release builds under the default host delegate.

## Calling back into JS

Native → JS work goes through the instance's `CallInvoker` (`runtime.md`): each `invokeAsync` is its own `RuntimeScheduler` task, held until the bundle has evaluated and dropped after teardown, so a callback's UI effects commit as an update of their own (RFC 0744). `invokeSync` borrows the runtime synchronously, so only another thread may call it (`event-loop.md`, "Synchronous access").

- **Platform callbacks:** a JS function passed to a platform method becomes a one-shot block (iOS) or `Callback` (Android) backed by `AsyncCallback`; a second call is `LOG(FATAL)` "Callback arg cannot be called more than once" on both platforms.
- **Platform promises:** iOS guards concurrent and repeated settlement with a mutex and logs the second as an error; Android's `PromiseImpl` ignores it.
- **The bridging handles** (`bridging/Function.h`, `Promise.h`, `LongLivedObject.h`):
  - `AsyncCallback<Args…>` is copyable and callable from any thread, any number of times; the one-shot rule above belongs to the platform wrappers, so keeping a JS function and calling it repeatedly takes a C++ module. Copies share one function. Each call moves its arguments into a task of its own, which converts them on the JS thread; nothing is coalesced, and the task runs at `ImmediatePriority` unless the call goes through `callWithPriority`.
  - `SyncCallback<R(Args…)>` returns a value and must be called with the runtime held ("Invoke only with exclusive JavaScript runtime access. Use AsyncCallback otherwise."); once its function is gone, a non-`void` call throws.
  - `AsyncPromise<T>` creates its JS promise on construction; `resolve` and `reject` work from any thread, and the first one wins.
  - `LongLivedObjectHandle<T>` underlies them: a weak reference to a holder that the runtime's `LongLivedObjectCollection` roots, plus a weak `CallInvoker`. It is constructed and locked with the runtime held and moved and destroyed anywhere. Dropping it defers the release to the JS thread (`reset(runtime)` releases inline for a caller holding the runtime), and if that dispatch is dropped, clearing the collection at teardown releases it: "Never fall back to acquiring or releasing a strong reference on the caller thread." Pieter De Baets in review of PR #59579: "The general design principle here is that SyncCallback and others never strongly retain any JS memory".

**Design rule:** Native code that outlives a call holds JS values only through `AsyncCallback`, `SyncCallback`, `AsyncPromise`, `AsyncEventEmitter` or `LongLivedObjectHandle`, never a bare `jsi::Value`, `jsi::Function` or `jsi::Runtime*` ("Holding a reference to the runtime is discouraged", `7a6a6ae2e63`). Core's exceptions are confined to the JS thread and bounded by the runtime's lifetime: `NativeMutationObserver` keeps a `jsi::Runtime*` and a strong `jsi::Function` because "this native module will never survive the runtime", and the interop modules cache `getConstants()` as a strong `jsi::Value`. A new exception needs the same argument, written down where it is made.

### Events

- **Typed:** an `EventEmitter<T>` in the spec (at most one payload, never an `ArrayBuffer`) becomes an `AsyncEventEmitter` in `TurboModule::eventEmitterMap_`, exposed to JS as `onFoo(listener)` returning `{remove}`. C++ modules call the generated `emitOnFoo(value)`; ObjC modules subclass the generated `Native*SpecBase` and Java modules the generated spec class, and emit through a callback that the `*SpecJSI` constructor installs when JS first looks the module up. Emitting is thread-safe, and each emit queues one task per listener at `ImmediatePriority`: `AsyncEventEmitter::emit` takes no priority and coalesces nothing. Events are not buffered: a platform module's emit before that lookup is a no-op, and an emit with no listener reaches no one.
- **Device events** (Status): `RCTEventEmitter sendEventWithName:` (iOS, which drops events until a JS `NativeEventEmitter` has called the module's `addListener`), `RCTDeviceEventEmitter.emit` (Android) and `TurboModule::emitDeviceEvent` (C++) all deliver to the one JS `RCTDeviceEventEmitter` (`global.__rctDeviceEventEmitter`), so their event names share a single namespace.

**Design rule:** Declare new events as typed `EventEmitter<T>`s, emit from any thread, and never rely on an event reaching JS before JS has subscribed. A high-rate stream doesn't emit per sample: it buffers natively and keeps at most one notification pending until JS drains the buffer through a synchronous method, as `IntersectionObserverManager::notifyObserversIfNecessary` and `takeRecords` do. A C++ module that needs a lower priority calls a kept `AsyncCallback` with `callWithPriority`, as `NativePerformance::createObserver` does at `IdlePriority`.

## Platform state: constants, then events

Core's modules for device and app state (`DeviceInfo` behind `Dimensions`, `AppState`, `Appearance`) share one shape: a synchronous read gives the starting value, and each later change arrives as an event carrying the new value. No event is replayed to a listener added after it, so the JS wrapper subscribes before it reads, as `Dimensions.js` does at module scope (`didUpdateDimensions`, then `NativeDeviceInfo.getConstants()`). That needs a read that is current when JS makes it: `RCTAppState` fixes its constant when the module is created, so `AppState.js` also asks `getCurrentAppState`.

- **The scope is the app, not the surface.** `didUpdateDimensions` names no surface, so every surface shares one `Dimensions`, measured on whichever window is key on iOS (`RCTKeyWindow()`) and on the current activity's window on Android. A surface's own size reaches JS as its root's layout.
- **A value with no event is frozen.** `I18nManager` reads its constants once at module scope, and `forceRTL` and `allowRTL` take effect on the next reload.
- **The platforms source these events differently.** iOS sends them from modules observing UIKit notifications: `RCTDeviceInfo`, and `RCTKeyboardObserver`, which observes only while JS listens. Android sends keyboard and orientation events, and runs the dimension check, from each `ReactRootView`'s global-layout listener, which acts only while its root view is attached. Android has only `keyboardDidShow` and `keyboardDidHide`, where iOS adds the `Will` and frame-change events.
- **Back is decided in JS after native has answered.** `ReactHostImpl.onBackPressed` emits `hardwareBackPress` and returns `true` whenever an instance is running, so the press is always consumed. `BackHandler` runs its handlers a task later, and if none returns `true` it calls `invokeDefaultBackPressHandler`, which runs the activity's default back on the UI thread (`ReactActivity` disables its always-enabled `OnBackPressedCallback` around it).
- **Android edge-to-edge is a process-wide Kotlin global**, `isEdgeToEdgeFeatureFlagOn`. It changes the window size `Dimensions` reports, root views' window offsets and `Modal`'s status-bar translucency. The generated entry point sets it from the `edgeToEdgeEnabled` Gradle property, and `ReactActivityDelegate.onCreate` sets it where Android enforces edge-to-edge (Status).

**Design rule:** Model new device or app state as a typed `EventEmitter<T>` on a spec, with a synchronous read of the current value and a stated scope (process, window or surface, named in the payload when narrower than the process); JS subscribes before it reads. A value that can change is never only a constant.

## Bindings and type checking

Codegen (`codegen.md`) gives each module a base to implement and pins its methods: the C++ `Native*CxxSpec<T>` checks each signature at compile time through `bridging::callFromJs` (`bridging/Class.h`); in ObjC, the `Native*Spec` protocol and a `Native*SpecJSI` that maps each JS name to a selector and a return kind; in Java, the `Native*Spec` class and a `Native*SpecJSI` that maps each method to a JNI signature. A Swift implementation sits behind an Objective-C++ class that conforms to the protocol (`apple.md`).

A binary answers for the spec it was built with, which an over-the-air JS update or a stale local build can make older than the JS calling it:

| Mismatch | C++ | ObjC | Java |
|---|---|---|---|
| Module or method missing | `get` returns `null`, `getEnforcing` throws; a missing method is `undefined` | same | same |
| Too few arguments | JS error for a missing required argument | unchecked; missing slots stay zeroed | JS error: the count must match exactly, optional trailing arguments included |
| Too many arguments | ignored | JS error, but a `Promise` method's resolve and reject count toward the limit | JS error |
| Wrong argument type | the `jsi` accessor throws, which surfaces as a JS error | unchecked; converted by the type JS passed | JS error naming the argument and both types |
| Wrong return type | does not compile | converted by the declared kind, unchecked | JS error |

`invokeObjCMethod` puts a `Promise` method's resolve and reject blocks after the last argument JS passed, not at the selector's positions, so on iOS any arity mismatch on a `Promise` method misplaces them.

**Design rule:** Write each binding for JS that is older or newer than the binary: feature-detect optional methods in JS, and make iOS methods tolerate a JS type they did not declare. "Optional" in a spec means optional for old binaries, not for the implementation: the C++ base and the ObjC protocol still require the method, and only the Java spec gives it a default body. How a spec may change, and `@react-native/compatibility-check`, which compares schemas for these breaks, are in `codegen.md`.

## Pure C++ modules and `react/bridging`

A C++ module subclasses its codegen'd `Native*CxxSpec<T>`, takes a `std::shared_ptr<CallInvoker>`, and implements `R method(jsi::Runtime&, Args…)` in C++ types. `bridging::fromJs` and `toJs` and the `Bridging<T>` specializations in `bridging/` convert, and a custom type adds its own specialization. Module code includes the public umbrellas `<React/NativeModuleCore.h>` and `<React/Bridging.h>`; `TurboModuleBinding.h`, `RCTTurboModuleManager.h` and `DefaultTurboModules.h` are for frameworks (`public-api.md`). `AsyncArrayBuffer` holds `ArrayBuffer` bytes for use off the JS thread (`acquire` aliases native-backed buffers and copies JS-heap ones). Core's own new modules are C++ (`NativeDOM`, `NativeMicrotasks`, `NativePerformance` and others, some behind feature flags).

Registration: on Android, the app's `cxxModuleProvider` in `OnLoad.cpp` (falling back to codegen's `autolinking_cxxModuleProvider`) or a `CxxReactPackage`; on iOS, a module provider named in `codegenConfig.ios`, or the factory delegate's `getTurboModule:jsInvoker:`; on the C++ host, a `TurboModuleProvider` in the list passed to its `ReactHost`, as Fantom's `TesterAppDelegate` does. Core's shared C++ modules are in `nativemodule/defaults/DefaultTurboModules.cpp`, which all three hosts consult. `registerCxxModuleToGlobalModuleMap` fills a process-wide map that only the iOS and Android managers read, after the delegate, so a module registered only there is missing on the C++ host and in Fantom. The map must be filled before JS asks for the module, and it serves libraries that cannot reach the app's delegate, such as Nitro Modules and MMKV (`e629a8552d5`).

A module that installs JSI globals of its own gets the runtime from a hook instead of keeping one:

- C++ `TurboModuleWithJSIBindings::installJSIBindingsWithRuntime`, called by `TurboModuleBinding::getModule` on every lookup, cache hits included, on every host.
- iOS `RCTTurboModuleWithJSIBindings installJSIBindingsWithRuntime:callInvoker:`, called once, when JS first looks the module up, on the JS thread even for a module created earlier on main.
- Android `TurboModuleWithJSIBindings.getBindingsInstaller()`, called once, at the first JS lookup.

**Design rule:** Install JSI globals from these hooks, never from a runtime kept after a method call, and make the C++ hook idempotent: it runs on every lookup.

## The legacy module interop

A module that is not a TurboModule (an `RCTBridgeModule` with `RCT_EXPORT_METHOD`s, a Java `NativeModule` with `@ReactMethod`s) is served by the legacy binding inside `nativeModuleProxy`:

- **iOS `ObjCInteropTurboModule`** (`RCTInteropTurboModule.mm`) reads the `__rct_export__` metadata that `RCT_EXPORT_METHOD` generates, so it knows three return kinds (`Promise`, `void`, and synchronous for anything else), converts every argument through `RCTConvert`, and converts returns by their runtime type. `ObjCTurboModule` itself applies `RCTConvert` to the `id` arguments of any method declared with `RCT_EXPORT_METHOD`, so that coercion belongs to the legacy macros, not to interop alone. With interop on, the manager scans `RCTGetModuleClasses()` (the classes `RCT_EXPORT_MODULE` registers from `+load`) when it is built and creates their instances lazily, but has the delegate build `extraModulesForBridge:` instances up front.
- **Android `JavaInteropTurboModule`** gets method descriptors by reflection over `@ReactMethod` (`TurboModuleInteropUtils`), which requires a method to return a value exactly when it is `isBlockingSynchronousMethod`. With interop on, `ReactPackageTurboModuleManagerDelegate` calls `createNativeModules` on every package that is not a `BaseReactPackage` when it is built, creating all their modules; with it off, such packages contribute nothing.
- **Both** cache `getConstants()` once and expose each constant as a property. TurboModules expose constants only through an uncached `getConstants()`, so JS wrappers cache them, as `Platform.ios.js` does.
- Any ObjC module that synthesizes `bridge`, TurboModule or not, receives an `RCTBridgeProxy` (`apple.md`).

The gates (status: SKILL.md, Active seams): on iOS, the process-wide `RCTEnableTurboModuleInterop`; on Android, the `useTurboModuleInterop` flag together with `enableBridgelessArchitecture`. Both layers' code sits inside `RCT_REMOVE_LEGACY_MODULE_INTEROP`, which CocoaPods and SwiftPM read from the environment (which builds can define it: SKILL.md, Active seams). With both `RCT_REMOVE_LEGACY_MODULE_INTEROP` and `RCT_REMOVE_LEGACY_COMPONENT_INTEROP` defined, `RCTBridgeModule.h` drops `RCT_EXPORT_METHOD` and `RCT_EXTERN_*` and `RCT_EXPORT_MODULE` emits only `+moduleName`, so any module still using them, TurboModule or not, fails to compile.

**Design rule:** New work must not depend on interop or legacy-macro behavior: constants as properties, `RCTConvert` coercion, `+load` registration, or the `bridge` property and its proxy.

## Adding to this layer

- **A new module:** a spec beside its code, a codegen'd registration (provider or package), lazy creation and a cheap `init`. A core C++ module also needs an entry in `DefaultTurboModules.cpp`, behind a feature flag while it rolls out.
- **A new argument or return type:** the schema, both parsers, the generators and the compatibility check (`codegen.md`); a `Bridging<T>` specialization; the conversions in each platform binding (`RCTTurboModule.mm`, `JavaTurboModule.cpp`); and, if it can be returned, a `TurboModuleMethodValueKind`, which both platforms treat as synchronous unless it is `VoidKind` or `PromiseKind`. A type missing from one binding works on the other platforms only.
- **A new host:** install `TurboModuleBinding` before the bundle runs, with a provider that caches, on a runtime that defines `RN$Bridgeless` (`ReactInstance` does).
- **A new holder of JS values:** build it on `LongLivedObjectHandle`, so that the collection releases it at teardown.
- **Tests:** `bridging/tests/` (handles, emitters, lifetimes), which OSS CI builds with the rest of `ReactCommon/**/tests` (`testing.md`); `nativemodule/core/tests/TurboModuleTestFixture.h`, a Hermes-backed fixture used only by RNTester's `NativeCxxModuleExampleTests`, which no OSS build compiles; its `TestCallInvoker` takes no lock, so a test of a module that schedules from its own thread needs a locked invoker, such as the file-private `ConcurrentTestCallInvoker` in `bridging/tests/BridgingTest.cpp`; and, for the iOS binding, repo-relative `packages/rn-tester/RNTesterUnitTests/RCTTurboModule*Tests.mm`, since OSS builds don't include `nativemodule/core/iostests/`.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Device events from modules (iOS's `RCTEventEmitter` base class, `RCTDeviceEventEmitter`, `emitDeviceEvent`) | legacy | none; still used by many core modules; typed `EventEmitter<T>` is the default for new events |
| iOS shared module queue | default | none |
| iOS `methodQueue` | legacy | none; marked `RCT_DEPRECATED` (`apple.md`) but still honored |
| iOS `requiresMainQueueSetup` inference from `init` or `constantsToExport` | legacy | none; applies when `+requiresMainQueueSetup` is absent |
| iOS eager main-queue modules (`unstableRequiresMainQueueSetup`) | default | an `unstable`-named opt-in per module in `codegenConfig.ios.modules`, which core uses for six; no flag; read from the app's `RCTDependencyProvider` (`apple.md`) |
| Typed `EventEmitter<T>` | default | none |
| `LongLivedObjectHandle`, with release always deferred | default | none |
| `CallbackWrapper` | legacy | none; deprecated in favor of `LongLivedObjectHandle` |
| `TurboModuleUtils.h` `Promise` and `createPromiseAsJSIValue` | legacy | none; holds strong `jsi::Function`s, unused in the repo but still in `<React/NativeModuleCore.h>` |
| `TurboModuleProviderFunctionType` and its `TurboModuleBinding::install` overload | being removed | none; deprecated, with no callers left, and its scheduled removal is overdue (`evolution.md`) |
| `enableModuleArgumentNSNullConversionIOS` (nested JS `null` reaches ObjC as `NSNull`) | gated | default `false`, release stage `none`, purpose `release`, expected `true`; no OSS provider overrides it |
| `traceTurboModulePromiseRejectionsOnAndroid` | gated | default `false`, release stage `none`, purpose `operational`, expected `true`; no OSS provider overrides it |
| Android edge-to-edge on Android 15 and later, for apps targeting SDK 35 or higher | default | none; `updateEdgeToEdgeFeatureFlag` turns it on, honoring a theme's opt-out only on Android 15 |
| Android edge-to-edge on older devices or targets | gated | the `edgeToEdgeEnabled` Gradle property, off unless set |
| Synchronous `void` platform methods | removed | none |
| `TurboCxxModule`, `RCTCxxModule`, Android `CxxModuleWrapper` registration | removed | the `ReactCommon/cxxreact/CxxModule.h` class remains, private, for legacy registry code |
| TurboModule on/off switches (`useTurboModules`, iOS `RCTTurboModuleEnabled()`) | removed | TurboModules are always on |

## Direction

- **Pure TurboModules, with interop compiled out eventually.** The iOS compile-out switches already drop the export macros along with interop; when they become the default is unsettled (`evolution.md`). Build new modules as codegen'd TurboModules and don't extend interop.
- **C++ as the shared implementation language, for advanced users.** Core's new modules are C++ in `DefaultTurboModules`, and `react/bridging` is public C++ API; Ramanpreet Nara (PR #44486): "c++ modules are already an advanced feature, that we only expect advanced users to use". Put logic both platforms need in a C++ module, and keep platform APIs in ObjC and Java modules.
- **Registration through codegen, not static side effects.** Codegen'd module providers, an optional `+moduleName`, and `+load` registration compiled out with interop. Register new modules through codegen'd providers.
- **Fewer queues; modules own their concurrency.** The shared queue, the recommendation of "handling the dispatch_async in the product layer" (`a0efa26065a`), and `performMethodInvocation`'s comment that its `methodQueue` support "may be removed for simplicity and consistency with Android".
- **Typed events replace device events.** Codegen emits `EventEmitter<T>` for all three languages, with payload rules aligned across them. Add events as typed emitters.
