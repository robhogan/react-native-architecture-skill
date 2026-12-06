# Runtime: hosts, instances, JSI and threads

This reference covers how React Native runs JavaScript: the long-lived host and the replaceable instance on Android, iOS and the C++-only host (ReactCxxPlatform), JSI and how it evolves, Hermes integration, which threads exist and what each owns, the executors and invokers that reach the runtime, `ContextContainer`, JS error handling, startup ordering and teardown. Paths are relative to `packages/react-native/` unless they start with `private/` or `packages/` (the repository root); `ReactAndroid/…/` abbreviates `ReactAndroid/src/main/java/com/facebook/react/`, and `RCTHost.mm`, `RCTInstance.mm` and `RCTJSThreadManager.mm` are in `ReactCommon/react/runtime/platform/ios/ReactCommon/`. Tasks, priorities, microtasks, timers and the semantics of synchronous access belong to `event-loop.md`; TurboModules and the JS value holders to `native-modules.md`; the renderer to `fabric.md`; DevTools targets to `devtools.md`; app integration and platform thread rules to `android.md` and `apple.md`; Hermes distribution to `build.md`; feature flags and the legacy-architecture removal to `change-management.md`.

## Layers and ownership

```
Platform host       Android ReactHostImpl (ReactAndroid/…/runtime/)    long-lived and cheap: lifecycle, reload, destroy,
                    iOS RCTHost                                         attached surfaces, bundle source, dev support,
                    C++ ReactHost (ReactCxxPlatform/react/runtime/)     inspector HostTarget, delegates
  └─ Platform instance   ReactInstance.kt + JReactInstance.cpp | RCTInstance.mm | inline in the C++ ReactHost
       owns the JS thread, TurboModule manager, Fabric binding or surface presenter, platform timer registry,
       ContextContainer entries, bundle loading, the route from JS errors to ExceptionsManager
       └─ ReactInstance (ReactCommon/react/runtime/ReactInstance.cpp)
            owns JSRuntime, RuntimeScheduler, BufferedRuntimeExecutor, TimerManager, JsErrorHandler,
            the callable-module table, inspector registration
            └─ JSRuntime (ReactCommon/jsitooling) → jsi::Runtime (Hermes)
```

Bridgeless is the only architecture: every host builds a `ReactInstance`, and every task that runs JavaScript enters through that instance's `RuntimeScheduler`.

- **The host is cheap and outlives instances.** Creating one must not be resource intensive, because "A host may be created before any intention of using React Native has been expressed" (`RCTHost.mm`). `ReactHostImpl` "can be constructed without initializing the ReactInstance, and it will continue to exist after the instance is destroyed", and its instance operations return tasks that wait for one. Product code reaches the instance only through the host (`RCTInstance.h`).
- **Host threading differs per platform.** `ReactHostImpl` confines its start, reload and destroy tasks to a single-thread `bgExecutor` and hops to the UI executor for Android lifecycle steps. `RCTHost` has no locks and is driven from main (`apple.md`). The C++ `ReactHost` reloads on a detached `ReactReload` thread and drops `runOnScheduler`, `runOnRuntimeScheduler` and `emitDeviceEvent` calls while `isReloadingReactInstance_` is set.
- **The C++ instance synchronizes itself.** `initializeRuntime`, `loadScript`, `callFunctionOnModule`, `registerSegment` and `handleMemoryPressureJs` schedule onto the JS thread, so hosts call them from any thread. The exceptions: `unregisterFromInspector()` "must be called on the main (non-JS) thread", `getJavaScriptContext()` hands out the raw runtime, and destruction has its own rules (Teardown).
- **Destruction runs in reverse member order.** `ReactInstance` declares `runtime_` first, so the runtime dies last, after `callableModules_` and `timerManager_`, which hold JSI functions and which the instance alone owns. The `RuntimeScheduler` is different: host objects also own it, so it normally dies while the runtime finalizes them, which JSI permits; its other strong holders, queued `requestIdleCallback` tasks among them, are listed in `event-loop.md` (Threads and lifetimes). The destructor clears the Hermes event-loop control pointer before any member dies, and quits the `TimerManager` explicitly so that its platform registry shuts down on the destroying thread, not wherever another holder drops the last reference (`2285512c90a`).
- **Some state is per process, not per instance.** Feature flags, the Hermes fatal handler (`std::call_once` in `HermesInstance.cpp`), `PerformanceEntryReporter::getInstance()` (a `FIXME` in `ReactInstance.cpp` asks to tie it to the runtime) and iOS's `RCTLogSetBridgeless*` registries are shared by every host in the process, and by the old and new instances that overlap during an iOS reload.

**Design rule:** State that must survive a reload (surfaces, bundle source, inspector `HostTarget`, delegates, and the module registry on iOS) goes on the host; anything that touches the runtime, its threads or JSI values goes on the instance and dies with it. Host code reaches the runtime only through the instance's executors, invokers and binding installers. New process-wide state must say what happens when two instances overlap.

## JSI

`ReactCommon/jsi/jsi/jsi.h` is the engine boundary. Hermes carries its own copy, and the two must match ("If the two JSI copies of JSI get out of sync, a build of Hermes won't be compatible with a build of React Native", website `bundled-hermes.md`; versioning in `build.md`).

- **Not thread-safe; React Native confines rather than locks.** A `Runtime` "cannot be used safely from multiple threads at once", and the application must ensure safe use of it and of every method taking `Runtime&`. JSI's `ThreadSafeRuntime` and `WithRuntimeDecorator` are used only by the legacy `ReactCommon/hermes/executor/` and tests. The decision was deliberate: "the runtime pointer is not thread-safe and its lifecycle must be managed correctly by owners" (Phillip Pan, `343a0d3cd82`).
- **JSI values die before the runtime.** "destruction of objects associated with the Runtime must be destroyed before the Runtime is destroyed, or from the destructor of a managed HostObject or HostFunction." JSI lets their destructors run on any thread ("Destructors (all but ~Scope), operators, or other methods which do not take Runtime& as an argument are safe to call from any thread"); React Native's teardown is stricter (Teardown).
- **Host destructors run anywhere.** A `HostObject`'s destructor runs when the GC finalizes it, inside the GC, where VM operations are unsafe: "You have no control over which thread it is called on". A host function's captured values are destroyed the same way, so whatever either captures must be safe to destroy on any thread.
- **Three ways to expose native objects.** `HostFunction` (globals such as `RN$handleException`), `HostObject` for property interception (`nativeModuleProxy`, `nativeRuntimeScheduler`, `nativeFabricUIManager`), and `NativeState` attached to a plain object for opaque handles (`ShadowNode`, `ShadowNodeWrapper`, the scheduler's `Task`), which costs no interception.
- **The host drains microtasks.** Hermes is created `withMicrotaskQueue(enableBridgelessArchitecture())`, so promise jobs wait for `RuntimeScheduler` to call `drainMicrotasks` (`event-loop.md`).
- **Optional engine features are interfaces.** `ICast::castInterface(UUID)` returns an interface or null: `IHermes`, `IHermesSHUnit` and `ISetEventLoopControl` (`ReactCommon/jsi/jsi/hermes-interfaces.h`), and `ISetFatalHandler`, probed on Hermes's root API rather than a runtime. `IRuntime` declares the base API (its planned successor is stated intent in `evolution.md`). Features not yet frozen, such as `ISerialization`, sit behind `JSI_UNSTABLE`.

**Design rule:** Evolve JSI additively and in two phases: add the method with a default implementation or as a new `castInterface` interface, land the engine side, and only then make it mandatory, "because the changes in Hermes don't propagate immediately to the React Native repository" (`244fe286a0b`). Never add an engine-specific method to `Runtime`, and never assume a probe succeeds.

## Engines

- **The factory seam.** `JSRuntimeFactory::createJSRuntime(msgQueueThread)` returns a `JSRuntime` (`getRuntime()`, `getRuntimeTargetDelegate()` for DevTools, `unstable_initializeOnJsThread()`). It lives in `ReactCommon/jsitooling` so that a third-party engine can implement it without a CocoaPods dependency cycle with the runtime pods (`31a8bb386d0`).
- **Hermes.** `HermesInstance::createJSRuntime` (`ReactCommon/react/runtime/hermes/`) installs the Hermes fatal handler once per process, sets a 3 GB maximum heap, enables sampling profiling and the host-drained microtask queue, optionally allocates in the old generation until TTI (`allocInOldGenBeforeTTI`, unsafe as a default because nothing guarantees the TTI signal that reverts it on every launch, `db375ab449b`), and stamps `Error.prototype.jsEngine = "hermes"`. Android's `HermesInstance`, iOS's `RCTHermesInstance` and the C++ host all wrap it.
- **The runtime is built off the JS thread.** The host's thread constructs it before anything else can reach it; only `unstable_initializeOnJsThread()` (Hermes: `registerForProfiling()`) runs on the JS thread ("TODO T194671568 Move the runtime constructor to the JsThread").
- **Hermes V1 is the only engine in core**, and the old opt-outs are ignored (Status). `ReactInstance::loadScript` evaluates a Static Hermes unit instead of the bundle when the runtime's `IHermesSHUnit::getSHUnitCreator()` returns one.
- **JSC lives outside core**, as the `@react-native-community/javascriptcore` factory; no podspec compiles `RCTJscInstance.mm`, though the `ReactCommon/jsc` sources remain.

**Design rule:** Engine-specific behavior goes behind `JSRuntimeFactory`/`JSRuntime` or a `castInterface` probe with a fallback, and shared code must keep working when the probe returns null.

## Getting onto the JS thread

All runtime work flows through one stack, bottom to top:

1. The JS `MessageQueueThread` (`ReactCommon/cxxreact/MessageQueueThread.h`), whose synchronous calls are reserved for setup and teardown: "Once quitSynchronous() returns, no further work should run on the queue."
2. The base `RuntimeExecutor`, built in the `ReactInstance` constructor: it holds the runtime and the JS thread weakly, posts to the JS thread, and turns any escaping `jsi::JSError` or `std::exception` into a fatal `JsErrorHandler::handleError`.
3. With a DevTools host target, a `BufferedRuntimeExecutor` that holds everything until the instance and runtime are registered with the inspector (`devtools.md`).
4. `RuntimeScheduler` (`RuntimeScheduler_Modern` in bridgeless): the event loop, which drains microtasks and updates the rendering after each task (`event-loop.md`).
5. The bundle buffer, a second `BufferedRuntimeExecutor` feeding the scheduler, and the executors and invokers handed to everyone else:

| Entry point | Waits for the bundle | Path | After teardown | Use for |
|---|---|---|---|---|
| `getUnbufferedRuntimeExecutor()` | no | `scheduleTask(Immediate)` on a raw scheduler pointer | "not safe to hold past shutdown by design" (`b043c2757b7`) | bindings the bundle reads while it evaluates |
| `getBufferedRuntimeExecutor()` | yes | weak reference to the buffer, then `scheduleTask(Immediate)` | dropped, unless a `CallInvoker` keeps the buffer alive (below) | calls into JS code; Android exposes it as `ReactContext.getRuntimeExecutor()` |
| `createJSCallInvoker()` → `CallInvokerImpl::invokeAsync` | yes, keeping its priority | buffer, then `scheduleTask(priority)` | dropped: locks a weak scheduler on every call | TurboModules and native callers (Android `CallInvokerHolder`, `-[RCTHost jsCallInvoker]`) |
| `CallInvokerImpl::invokeSync` | no | `executeNowOnTheSameThread` | dropped once the scheduler is gone; see below | synchronous native → JS calls from a non-JS thread |
| `callFunctionOnModule` | yes | buffer, then the callable-module table | hosts guard the instance (`callWithExistingReactInstance`, `_invalidationMutex`) | `RCTDeviceEventEmitter.emit`, `AppRegistry`, `HMRClient` |
| `getRuntimeScheduler()` | no | direct | strong pointer | framework code; `ContextContainer` stores it weakly under `RuntimeSchedulerKey` |

`initializeRuntime`, `loadScript`, `registerSegment` and `handleMemoryPressureJs` use `scheduleWork`, the unbuffered path.

- **Why two executors.** The buffer "ensures that the main JS bundle finished execution before any JS queued into it from C++ are executed", and the unbuffered executor is for work that doesn't need that, such as "setting global variables into JS runtime" (`ReactInstance.cpp`). So bindings that JS reads while the bundle evaluates go unbuffered (TurboModules on Android, and `nativeFabricUIManager` through the `Scheduler` toolbox's `bridgelessBindingsExecutor`), and calls into JS modules go buffered.
- **One ordered stream.** `CallInvokerImpl` shares the instance's buffer, so async `CallInvoker` calls and work on the buffered executor enter the scheduler in submission order, and after the flush the buffer passes work straight through without locking. What order survives inside the scheduler is `event-loop.md`'s ("Order between channels"); startup relies on that order for bindings scheduled before `loadScript`.
- **The flush happens once,** at the end of `loadScript`'s task, after `setRuntimeReady()`. `loadScript` has no try/catch, so a bundle that throws while evaluating never flushes the buffer, and parked work dies with the instance.
- **The teardown guards have holes.** `getBufferedRuntimeExecutor()` is safe to hold past teardown only because it holds the buffer weakly, and the buffer reaches the scheduler through a raw pointer. `CallInvokerImpl` holds the buffer strongly, so while any `CallInvoker` outlives the instance, a buffered executor held past teardown still reaches the buffer and, once the buffer has flushed, can pass work to a destroyed scheduler; `RuntimeExecutorShutdownTest` holds no `CallInvoker`. `invokeSync` has no guard beyond the weak scheduler: if the scheduler outlives the runtime, or the JS thread has quit (as it has early in Android teardown), the base executor drops the capture task and the caller blocks forever in `executeSynchronouslyOnSameThread_CAN_DEADLOCK`, waiting for a runtime that never arrives. Both follow from the code; no test covers either.
- **Fabric is unbuffered on Android and iOS.** `FabricUIManagerBinding::installFabricUIManager` replaces the buffered executor it receives with `runtimeScheduler->scheduleWork` and leaves `bridgelessBindingsExecutor` unset ("TODO: (T132338609) runtimeExecutor should execute lambdas after main bundle eval, and bindingsInstallExecutor should execute before"), so Android surface start relies on `ReactHostImpl` having scheduled `loadScript` first. On iOS, `RCTInstance` inserts `RuntimeSchedulerKey` before it creates the `RCTSurfacePresenter`, so the presenter's `_createScheduler` makes the same replacement; bindings get the unbuffered executor, and `RCTHost` starts surfaces through the buffered one. Only the C++ host gives the renderer the buffered executor.

**Design rule:** Choose the entry point by what the work needs. A global the bundle reads while evaluating goes through a `BindingsInstallFunc` or the unbuffered executor; a call into JS code goes through the buffered executor or a `CallInvoker`; `invokeSync` never assumes the bundle has run. Never post JS work to the `MessageQueueThread` directly: a DevTools executor that bypassed the scheduler left microtasks undrained (`3dfe22bd274`). Anything that holds the buffer strongly must check a weak scheduler before each call, as `CallInvokerImpl` does.

## Threads

| Thread | Android | iOS | C++ host | Owns |
|---|---|---|---|---|
| JS | `mqt_v_js` Looper, `THREAD_PRIORITY_DISPLAY` | `com.facebook.react.runtime.JavaScript` `NSThread` with a run loop (`RCTJSThreadManager`), user-interactive QoS, `RCTMessageThread` | from the `MessageQueueThreadFactory` key (`MessageQueueThreadImpl` by default) | the runtime, the event loop, `TimerManager` state, React render, and commit and layout for JS-driven updates |
| Main / UI | `UiThreadUtil`, Choreographer | main queue; the inspector `HostTarget` executor | the embedder's | mounting and platform lifecycle; borrows the runtime synchronously |
| Native modules | `mqt_v_native` (async TurboModule methods, eager module init) | per-module method queues or the shared TurboModule queue (`native-modules.md`) | none: C++ modules run inline | module work that must not block JS |
| Host | `bgExecutor` | the caller (main) | the caller; `ReactReload` on reload | lifecycle; touches JSI only to build the runtime before publishing it and, on Android and the C++ host, to destroy it after the JS thread has quit |

- **Synchronous borrowing** is the one way another thread runs JavaScript. `RuntimeScheduler::executeNowOnTheSameThread` parks the JS thread inside `executeSynchronouslyOnSameThread_CAN_DEADLOCK` while the calling thread runs one event-loop tick with exclusive access ("Both JS and UI thread are blocked", `EventBeat.h`). So "the JS thread" means whichever thread holds the runtime, and a JS-thread callback must not assert thread identity. On iOS a main-thread borrower pumps `RCTUnsafeExecuteOnMainQueueSync` work while it waits, so a JS → main synchronous call does not deadlock against it. Semantics and deadlock rules: `event-loop.md`, `apple.md`.
- **There is no background layout thread.** Layout runs in the commit, on the committing thread (`fabric.md`).
- **Timers are driven per platform and run on JS.** iOS adds the `RCTDisplayLink` to the JS thread's run loop in `initializeRuntime`, and Android fires timers from Choreographer on the UI thread; either way `TimerManager::callTimer` only schedules a task, and timer state is touched only on the JS thread (`event-loop.md`).

**Design rule:** Name the thread every new callback runs on and the thread that destroys each new object. Don't add blocking waits between the UI and JS threads outside the coordinated primitives, and never hold a lock across a call that can re-enter JavaScript or wait for the main thread (`apple.md`, "Deadlock hazards").

## Startup

0. **Feature flags** are per process and frozen at first read, so OSS hosts install their release-level provider before the first instance is created (`change-management.md`).
1. **Instance construction, on the host thread.** Create the JS thread and the runtime from the factory, then `ReactInstance`: the scheduler, the inspector-setup buffer and registration (with DevTools), a direct post registering the scheduler as Hermes's `IEventLoopControl` ("useful for the Hermes implementation of Workers", `18ef5d1b6b5`), and the bundle buffer. Around it the platform instance creates the timer registry, the `CallInvoker`, the TurboModule manager, the Fabric binding or surface presenter, and the `ContextContainer`.
2. **`initializeRuntime`, a JS-thread task scheduled before the bundle:** `nativePerformanceNow`, `nativeRuntimeScheduler`, `unstable_initializeOnJsThread()`, the read-only `RN$Bridgeless` and diagnostic flags, a writable `globalEvalWithSourceUrl`, the `RN$` error globals, `RN$registerCallableModule` and the timer host functions, then the platform's `BindingsInstallFunc`. That installs `nativeLoggingHook` and the app's bindings on every host (Android `ReactHostDelegate.bindingsInstaller`; iOS `host:didInitializeRuntime:`), plus the TurboModule bindings and the native component lookup (`bindHasComponentProvider`) on iOS and the C++ host; iOS then adds its display link and starts fetching the bundle. `defineReadOnlyGlobal` throws if the global already exists.
3. **Other bindings, unbuffered.** Android installs TurboModules, `ComponentNameResolverBinding` and, under `useNativeViewConfigsInBridgelessMode`, `UIConstantsProviderBinding` as separate tasks after `initializeRuntime`'s, and the TurboModule task must follow it, because `TurboModuleBinding::install` checks for `RN$Bridgeless`. `Scheduler` installs `nativeFabricUIManager` (`UIManagerBinding`).
4. **`loadScript`.** Android's `ReactHostImpl` calls it right after constructing the instance; iOS calls it when the fetch started in step 2 completes. The task runs `beforeLoad` (iOS blocks there until main-queue module setup finishes, `apple.md`), evaluates the bundle or SH unit, calls `setRuntimeReady()` unless a fatal was already handled, flushes the buffer, then runs `afterLoad` (iOS posts its did-load notifications).
5. **Inside the bundle.** Metro's polyfills run first (`@react-native/js-polyfills` sets `global.ErrorUtils`), then `react-native/setup-env` as a run-before-main module, which registers the callable modules, installs the JS error handler and sets `global.RN$AppRegistry` (`public-api.md`); then the main module registers components.
6. **Surfaces.** `SurfaceHandler` → `UIManager::startSurface` → `AppRegistryBinding::startSurface` → `RN$AppRegistry.runApplication`. `RCTHost` starts surfaces through the buffered executor; Android relies on the ordering in step 4.

Android's `onReactContextInitialized` listeners and iOS's `hostDidStart:` fire when the instance exists, not when the bundle has run; native code that calls JS from them relies on the buffer for ordering.

**Design rule:** A JS module that native code calls must be registered while the bundle evaluates. Calling an unregistered one throws inside a buffered task, which is fatal ("Module has not been registered as callable"). A binding that probes another binding or a flag global must be scheduled after it on every host.

## Teardown and reload

- **Android** (`ReactHostImpl.getOrCreateDestroyTask`, `getOrCreateReloadTask`): reset the instance task reference first, so no new work reaches the old instance; on UI, unregister from the inspector and move to `onHostDestroy`; on the host thread, stop attached surfaces (a `Scheduler` destroyed with live surfaces asserts); on UI, run the before-destroy listeners and destroy the context; on the host thread, `ReactInstance.destroy()` quits and joins `mqt_v_native` and `mqt_v_js`, invalidates TurboModules, Fabric and the timer manager, and `resetNative()` destroys the C++ instance and runtime. Reload and destroy wait for each other, and a reload creates the new instance only after the old one is destroyed.
- **iOS** (`-[RCTInstance invalidate]`): set `_valid = false` under `_invalidationMutex` (`callFunctionOnJSModule:` checks `_valid` and dereferences under the same mutex), and suspend the surface presenter outside it; on main, stop the renderer scheduler's layout-animation observer; then on the JS thread, invalidate TurboModules (each on its own queue, the JS thread waiting), release the renderer scheduler before the runtime "so its queued JSI handles remain valid", destroy the `ReactInstance` and runtime, and end the thread. `RCTHost` creates the replacement instance at once, so the old teardown overlaps the new startup on a second JS thread.
- **C++ host** (`ReactHost::destroyReactInstance`): unregister from the inspector, stop surfaces, `quitSynchronous()` the JS thread, then destroy the Fabric `Scheduler` and the instance.

Invariants a change must keep:

- **The runtime is destroyed with exclusive access:** on the JS thread (iOS), or after the JS thread has quit (Android and the C++ host), never while a JS-thread task can still run.
- **Work that arrives after teardown is dropped,** not run or crashed on: the buffered executor holds its buffer weakly (`RuntimeExecutorShutdownTest`), CallInvokers check a weak scheduler on every call, platform timer registries (on Android, `JJSTimerExecutor`) hold the `TimerManager` weakly, `callWithExistingReactInstance` drops with a soft exception, and `RCTMessageThread` and `MessageQueueThreadImpl` drop posts after quitting.
- **Objects holding JSI handles are released before the runtime, with the same exclusive access.** `LongLivedObjectHandle` states the rule: keep every strong reference "within a scope that has exclusive access to the JavaScript runtime", and clear the collection before destroying its runtime. Objects whose callbacks fire on main are stopped on main first.
- **Native handles that can outlive a call never strongly retain JS values.** Callbacks, promises and emitters hold them through the per-runtime `LongLivedObjectCollection`, which is cleared when the `nativeModuleProxy` host object dies; the holder types and core's few exceptions are in `native-modules.md`.

**Design rule:** For anything new that can outlive an instance, state what holds it, what happens to work submitted after teardown, and which thread destroys it, and add a shutdown test like `RuntimeExecutorShutdownTest` (`ReactCommon/react/runtime/tests/cxx/`).

## JS errors

`JsErrorHandler` (`ReactCommon/jserrorhandler/`) is the single sink. Errors that escape the base executor or a scheduler task are fatal, and the scheduler clears its task and rendering queues before reporting (`RuntimeScheduler_Modern::handleTaskError`), so a fatal also drops every queued native → JS call (`event-loop.md`). Apart from DevTools' injected scripts, core catches JS errors nowhere else on the way into JS: `loadScript` and `callFunctionOnModule` let them reach the scheduler.

- **Two pipelines.** Before the bundle has finished (`isRuntimeReady()` false), or always under `useAlwaysAvailableJSErrorHandling` (Status), the C++ pipeline builds a `ProcessedError`, logs it to `console.error`, notifies the `RN$registerExceptionListener` listeners (LogBox, which can `preventDefault`), and calls the platform's `onJsError`. Otherwise it calls JS's `ErrorUtils.reportFatalError` or `reportError` (ExceptionsManager), falling back to the C++ pipeline if that throws. JS reaches the C++ pipeline through `RN$handleException`.
- **Only the first fatal reaches the platform.** After it, "the runtime starts tearing down", so later fatals "will most likely be just noise" (`c02e3b1c601`). Native → JS calls are not suppressed after a fatal.
- **The platform sink must outlive the instance:** it "Should be implemented by something that can outlive the react instance (both before init and after teardown)" (`JsErrorHandler.h`). Android routes to `ExceptionsManager`, whose fatal `JavascriptException` reaches `ReactHostImpl.handleHostException`: dev support, or `ReactHostDelegate.handleInstanceException`, then destroy. The default delegate rethrows, so a release app crashes before the destroy. iOS calls the deprecated delegate method or `ExceptionsManager`, which shows a RedBox in development and, in release, reloads while `maxReloadAttempts` allows and otherwise calls `RCTFatal`.

**Design rule:** Don't catch JS exceptions at a new native → JS entry point to report them as soft errors; let them reach the executor or scheduler handler, so that they are fatal and clear the queues like every other JS error.

## The bridge and what replaced it

| Bridge responsibility | Bridgeless mechanism | Owner |
|---|---|---|
| JS → native calls (`MessageQueue` batching) | TurboModule host objects behind `nativeModuleProxy`, installed before the bundle | `native-modules.md` |
| Native → JS calls (`callFunctionReturnFlushedQueue`) | `callFunctionOnModule` on the `RN$registerCallableModule` table, buffered | here |
| UI operations and events | `nativeFabricUIManager`, the C++ shadow tree, `EventDispatcher` and `EventBeat` | `fabric.md`, `events.md` |
| Timers and microtasks (`JSTimers`, a Promise polyfill on `setImmediate`) | `TimerManager` host functions; the engine's microtask queue | `event-loop.md` |
| Errors and bootstrap globals (`ExceptionsManager` over the bridge, `JSIExecutor`'s globals) | `JsErrorHandler`, and read-only `RN$` globals installed in `initializeRuntime` | here |

Bridgeless guarantees `RN$Bridgeless === true`, unbatched JS → native calls whose arguments convert directly from JSI values, one event loop per instance, and, apart from the legacy raw-pointer accessors, a runtime reachable only through executors, invokers and binding installers.

- **The bridge is unreachable** (status: SKILL.md, Active seams). Its C++ (`cxxreact`'s `Instance`, `NativeToJsBridge` and `JSExecutor`, `ReactCommon/jsiexecutor/`, `ReactCommon/hermes/executor/`) is mostly behind `RCT_REMOVE_LEGACY_ARCH` guards; `ReactCommon/hermes/executor/` has none. Live code still uses `cxxreact`'s `MessageQueueThread`, `JSBigString`, `ReactMarker` and `TraceSection`.
- **Interop keeps the bridge's surface over the instance:** `RCTBridgeProxy` for legacy iOS modules, `BridgelessCatalystInstance` and a `getJSModule` proxy that calls `callFunctionOnModule` on Android (`apple.md`, `android.md`, `native-modules.md`).

**Design rule:** When something works with the bridge and not bridgeless, add parity to the bridgeless instance or to an interop shim, with a test; never add a dependency on `cxxreact`'s bridge, `jsireact` or `RCTBridge`. New legacy-only C++ goes under `#ifndef RCT_REMOVE_LEGACY_ARCH`.

## Dependency injection and the C++-only host

- **`ContextContainer`** (`ReactCommon/react/utils/ContextContainer.h`) is the dependency-injection container through which hosts pass platform services to shared C++. Values must be copyable; `insert` does nothing if the key exists; `at` asserts and throws on a missing key; `find` returns an optional. Lookups are unchecked `static_cast`s from `shared_ptr<void>`, so a key's value type is part of its contract. Hosts insert the `RuntimeScheduler` (as a `weak_ptr`), platform services such as `RCTImageLoader` and `FabricUIManager`, and factories such as `MessageQueueThreadFactory`.
- **The other seams** are interfaces each host implements: `JSRuntimeFactory`, `MessageQueueThread`, `PlatformTimerRegistry`, `JsErrorHandler::OnJsError`, `BindingsInstallFunc`, and the inspector's `HostTargetDelegate`.
- **ReactCxxPlatform** (`ReactCxxPlatform/react/`) is a host with no Android or iOS layer: Hermes, C++ TurboModule providers, and dev-server and inspector support. It is not in the npm package and its headers carry no stable-API tier; its consumer in this repo is Fantom (`private/react-native-fantom/tester/`), which injects a manually flushed JS queue through `MessageQueueThreadFactory`, stub HTTP and WebSocket factories, and its own timer registry (`ReactInstanceConfig::platformTimerRegistryFactory`, "a seam for tests"). Fantom therefore exercises the shared runtime and renderer (`testing.md`).

**Design rule:** Give the C++ core a new capability as an interface or a `ContextContainer` key read with `find()` and a fallback, not as platform `#ifdef`s; wire it in all three hosts in the same order relative to `loadScript`, and keep Fantom building.

## Reviewing a change here

- **Threads and values.** Which thread runs each new callback, touches the runtime, and destroys each object? Does a native object capture a `jsi::Value`, `jsi::Function`, `jsi::Object` or `jsi::Runtime&`, and is it released before the runtime with exclusive access?
- **Entry point.** Must the work wait for the bundle (buffered executor, `CallInvoker`) or exist while it evaluates (`BindingsInstallFunc`, unbuffered executor)? Does it enter through the `RuntimeScheduler`, and do escaping exceptions still reach `JsErrorHandler` as fatal?
- **Teardown.** What happens if the instance is destroyed or reloaded while this work is queued or this object is held? Is the drop tested?
- **All hosts.** Do Android, iOS and the C++ host wire it in the same order? Is a `jsi.h` change additive and coordinated with Hermes's copy?
- **Tests.** Instance and executor behavior: `ReactCommon/react/runtime/tests/cxx/` (`ReactInstanceTest`, `BufferedRuntimeExecutorTest`, `RuntimeExecutorShutdownTest`), which OSS CI runs through Fantom's `testReactCommon`. iOS invalidation: `packages/rn-tester/RNTesterUnitTests/RCTInstanceInvalidationTests.mm` (`ReactCommon/react/runtime/iostests/` is not built in OSS). JS-visible behavior: Fantom.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Bridgeless `ReactInstance` | default | `enableBridgelessArchitecture` (`true`, stage `stable`) |
| Buffered `CallInvokerImpl` | default | no gate (its flag was removed) |
| `RuntimeSchedulerCallInvoker` | legacy | `[[deprecated]]` in favor of `ReactInstance::createJSCallInvoker()` |
| Hermes V1 | default | the only engine in core; `hermesV1Enabled=false` ignored; `RCT_HERMES_V1_ENABLED` forced to `1` |
| JSC | removed | core builds none; a third-party `JSRuntimeFactory` with `USE_THIRD_PARTY_JSC=1` or `useThirdPartyJSC` |
| Static Hermes unit in `loadScript` | experimental | only when the runtime returns a non-null `IHermesSHUnit::getSHUnitCreator()` |
| `ISerialization` | experimental | `JSI_UNSTABLE`, which no React Native build defines |
| `allocInOldGenBeforeTTI` | gated | Hermes factory argument, false in every default wrapper |
| One C++ pipeline for JS errors (`JsErrorHandler`) instead of the JS path through `ErrorUtils` and `ExceptionsManager` | gated | `useAlwaysAvailableJSErrorHandling` (`false`, stage `none`, purpose `release`); the C++ pipeline already handles errors before the bundle has run, and errors whose report through JS throws |

## Direction

- **Finish removing the bridge.** Live code cuts its dependencies on `cxxreact`'s bridge target (`ErrorUtils` moved into `jserrorhandler`, which "becomes a standalone leaf", `07816cba564`). Build on `ReactInstance`, never on bridge-era classes.
- **Narrow runtime access.** Raw runtime pointers give way to executors, CallInvokers and JS-thread binding installers (BlobModule moved off a raw pointer to `TurboModuleWithJSIBindings` "for safe JSI access", `b20d7fccc81`). New native code reaches JS through `createJSCallInvoker()` or a `BindingsInstallFunc`.
- **Tighter executor and teardown contracts.** Native → JS work converges on one ordered buffer that drops it after teardown, backed by shutdown tests; the holes listed under "Getting onto the JS thread", and the strong `getRuntimeScheduler()`, are where the next fixes belong.
- **One error pipeline.** `useAlwaysAvailableJSErrorHandling` retires the JS `ErrorUtils` path, so new error reporting must work in the C++ pipeline.
- **The engine grows through interfaces.** JSI gains functionality through `castInterface`, and Hermes gains host-integrated features such as Workers through `IEventLoopControl`.
