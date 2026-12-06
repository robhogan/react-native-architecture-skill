# The Apple platform layer

This reference covers React Native's Apple layer: app integration (the factory, its delegates, scenes and root views), what `RCTHost` and `RCTInstance` add on iOS, the main-thread and deadlock rules, how Objective-C++ plugs into the C++ core, the Objective-C module surface, Swift and header rules, other Apple platforms, and what remains of the legacy architecture on iOS. Paths are relative to `packages/react-native/` unless they start with `private/` or `packages/` (the repository root); `RCTHost`, `RCTInstance`, `RCTJSThreadManager`, `ObjCTimerRegistry` and `RCTHermesInstance` are in `ReactCommon/react/runtime/platform/ios/ReactCommon/`, and the integration classes in `Libraries/AppDelegate/`. Neighbors: `runtime.md` (host and instance lifecycle, executors, startup, teardown), `event-loop.md` (synchronous runtime access, timers), `native-modules.md` (module lookup, creation, method queues, interop), `mounting.md` and `components.md` (iOS mounting, component views, the view interop), `build.md` (CocoaPods, SwiftPM, the prebuilt and its headers), `public-api.md` (API tiers) and `change-management.md` (release levels, the cross-platform legacy-removal timeline).

## Where the code lives

| Directory | Contents |
|---|---|
| `Libraries/AppDelegate/` | `RCTReactNativeFactory`, `RCTDefaultReactNativeFactoryDelegate`, `RCTRootViewFactory`, `RCTDependencyProvider`, the deprecated `RCTAppDelegate` (pod `React-RCTAppDelegate`, Swift module `React_RCTAppDelegate`) |
| `ReactCommon/react/runtime/platform/ios/ReactCommon/` | `RCTHost`, `RCTInstance`, `RCTJSThreadManager`, `ObjCTimerRegistry`, `RCTHermesInstance` |
| `React/Base/` | `RCTUtils` (main-queue helpers, `RCTKeyWindow`), `RCTAssert`, `RCTDefines`, `RCTBridgeModule.h`, surface hosting views, the `RCTBridge`, `RCTRootView` and `RCTSurface` stubs, `RCTBridgeProxy` |
| `React/Fabric/` | the renderer's iOS binding and the component views (`mounting.md`, `components.md`) |
| `React/CoreModules/`, `Libraries/{Image,Network,Blob,LinkingIOS,…}/` | core modules |
| `React/Views/`, `React/Modules/`, `React/CxxBridge/` | what the view interop still uses (`RCTViewManager`, `RCTComponentData`), the `RCTUIManager` stub, `RCTEventEmitter`, and `RCTMessageThread`, the JS thread's queue |
| `ReactCommon/**/platform/ios/` | shared C++ classes implemented in Objective-C++: `ImageManager`, `TextLayoutManager`, host colors, `RCTTurboModuleManager`, synchronous runtime access |
| `ReactApple/` | where new Apple-only libraries go, per its README: `RCTFoundation` (`RCTDeprecation`), `RCTSwiftUI`, `RCTSwiftUIWrapper`, `RCTAnimatedModuleProvider` |

## Integration: factory, delegate, root view

`RCTReactNativeFactory` is the entry point for every kind of app. It replaced subclassing `RCTAppDelegate`, which "introduced strong coupling between React Native and AppDelegate pattern" and so blocked the scene lifecycle (`74de9526ab6`). An app keeps a factory and a delegate, usually a subclass of `RCTDefaultReactNativeFactoryDelegate`, and either calls `startReactNativeWithModuleName:inWindow:…` (with `launchOptions:` from an app delegate or `connectionOptions:` from a scene delegate) or asks `rootViewFactory` for a `UIView` to place in any view controller (brownfield), optionally starting the host early with `initializeReactHostWithLaunchOptions:…`.

- **A delegate chain with defaults.** The factory implements `RCTTurboModuleManagerDelegate`, `RCTHostDelegate` and `RCTComponentViewFactoryComponentProvider`, and for most methods calls its delegate when it `respondsToSelector:`, else a default (`RCTCoreModulesClassProvider`, `DefaultTurboModules::getTurboModule`, `RCTAppSetupDefaultModuleFromClass`, the dependency provider's maps). `RCTInstance` repeats the pattern one layer down, so a module lookup passes through the instance, the factory and the app's delegate, each with a default. The chain has gaps:
  - The factory implements neither `loadBundleAtURL:onProgress:onComplete:` nor the deprecated `host:didReceiveJSErrorStack:…`, and its `unstableModulesRequiringMainQueueSetup` reads only the dependency provider. `RCTHost` asks the factory, so a factory delegate's overrides of these three are never called.
  - `createRootViewController`, `setRootView:toRootViewController:`, `customizeRootView:` and `createJSRuntimeFactory` are required and called unchecked, and their defaults, with `getModuleProvider:`'s lookup of codegen's module providers, live in `RCTDefaultReactNativeFactoryDelegate`, not the factory. A delegate that doesn't subclass it must implement them all, and gets no module providers without its own `getModuleProvider:`.
- **App code arrives through `RCTDependencyProvider`.** Codegen writes `RCTAppDependencyProvider` into the app (`scripts/codegen/templates/RCTAppDependencyProviderMM.template`): third-party component classes, module providers, main-queue-setup modules, and the image loaders, decoders and URL handlers that `RCTAppSetupDefaultModuleFromClass` injects into `RCTImageLoader` and `RCTNetworking`. It keeps one app's generated code out of React Native's pods, which otherwise can't be prebuilt, since "React Codegen can contains App Specific modules and components" (`41c2502b365`). It has its own pod, `ReactAppDependencyProvider`, because Swift apps import it and "ReactCodegen contains some headers with some C++ code that Swift can't really process" (`102062fbc7d`). Its maps resolve classes with `NSClassFromString` and skip a missing one ("Nil for a library this target does not link (an app extension, macOS)", `RCTThirdPartyComponentsProviderMM.template`). Nothing enforces the provider (Status): without one, an app silently loses library components, module providers and main-queue modules.
- **Some state is per process.** The first factory installs the feature-flag preset for its `RCTReleaseLevel`, and a later one with another level raises (`change-management.md`). Each factory sets the process-wide default color space and becomes the `thirdPartyFabricComponentsProvider` of the `RCTComponentViewFactory` singleton, one weak pointer, so the newest factory's delegate supplies third-party components for every host. Also process-wide: the reload listener table (one Cmd+R reloads every host), `RCTLog`'s bridgeless module registry (the last instance to start wins) and `RCTEnableTurboModuleInterop`.
- **Scenes.** From the iOS 27 SDK on, Apple requires the UIScene lifecycle (0.88 post). `RCTKeyWindow()` takes the key window of the foreground `UIWindowScene`, falling back to `delegate.window` only for apps without a `UIApplicationSceneManifest`. One scene is supported (`UIApplicationSupportsMultipleScenes` false); nothing checks it, and the `RN_ALLOW_MULTIPLE_SCENES` switch that `RCTAppDelegate.h` documents is implemented nowhere. The SceneDelegate entry points turn only the first URL context and user activity into launch options, and the scene delegate forwards later ones to `RCTLinkingManager` (`private/helloworld/ios/HelloWorld/SceneDelegate.swift`). The iOS 27 SDK ignores `UIApplication`'s status-bar setters, so `RCTStatusBarManager` writes `RCTStatusBarAppearance`, and "Custom root view controllers must return the `RCTStatusBarAppearance` values" (`edf2b86e63b`).

**Design rule:** Add an integration hook as an optional method on `RCTReactNativeFactoryDelegate` (or a protocol it adopts), forwarded by the factory with `respondsToSelector:` and backed by a default, and make it work for AppDelegate, SceneDelegate and brownfield hosts alike. A new required method breaks every delegate that doesn't subclass `RCTDefaultReactNativeFactoryDelegate`, and a method the factory doesn't forward is silently ignored. Don't add behavior to `RCTAppDelegate`, don't read `UIApplication.delegate.window`, and say what a second factory or host sees of new process-wide state.

**Design rule:** React Native's pods never import app-generated code or link app classes by symbol. Reach them through `RCTDependencyProvider`, a delegate method or a codegen'd name-to-class map resolved with `NSClassFromString`, and tolerate a missing class.

## Host and instance

The lifecycle shared by every platform is in `runtime.md`; this is what iOS adds.

```
App (AppDelegate / SceneDelegate / view controller)
 ├─ strong ─► RCTReactNativeFactory ─ weak ─► delegate (bundleURL, dependencyProvider, overrides)
 │             └─ RCTRootViewFactory: holds the factory weakly as TurboModule and host delegate
 │                 └─ RCTHost: created with the first view or by initializeReactHost…; survives reloads
 │                     owns RCTBundleManager, RCTModuleRegistry, the inspector HostTarget, launch options
 │                     holds std::vector<__weak RCTFabricSurface *>
 │                     └─ RCTInstance: replaced on every reload
 │                         owns RCTJSThreadManager (the JS thread), C++ ReactInstance, RCTTurboModuleManager,
 │                         RCTBridgeProxy, RCTSurfacePresenter (RCTScheduler, RCTMountingManager), RCTDisplayLink
 └─ window.rootViewController.view = RCTSurfaceHostingProxyRootView
                                       └─ strong ─► RCTFabricSurface (SurfaceHandler; weak ─► presenter)
                                                      └─ strong ─► RCTSurfaceView (created on main)
```

- **The host is long-lived; the instance is not.** `RCTInstance` "should never be instantiated in product code, but rather accessed through RCTHost" (`RCTInstance.h`). A reload invalidates the instance and builds the next at once, with a new JS thread, runtime, module manager, presenter and runtime factory, calls `hostDidStart:` again, and points each live surface at the new presenter.
- **The view hierarchy owns surfaces.** `RCTSurfaceHostingView` "retains the surface object" and stops it in `dealloc`; the host holds surfaces weakly. `RCTHost` starts a surface through the buffered runtime executor, so after the bundle has run, and `start` attaches the root view on main "synchronously because right after we start a surface, it can initiate an update that can query the root component" (`RCTFabricSurface.mm`).
- **Ownership runs down; references up are weak.** The factory holds its delegate weakly, and the root view factory, host and instance hold the factory weakly, so the app retains both.
- **Per-instance objects expire on reload.** `-[RCTHost jsCallInvoker]` is "Null before `start` and while a reload replaces the instance; every reload creates a new invoker, so read it again after `hostDidStart:`" (`RCTHost.h`). An old invoker is safe to hold, since work sent to it is dropped; an old presenter or scheduler belongs to a torn-down runtime.
- **The host has no thread of its own.** `RCTHost`'s methods take no locks and assert no thread, and its initializer allows an off-main caller (it registers for reload commands through `RCTExecuteOnMainQueue`). But reload commands normally arrive on main (the dev menu, `DevSettings`, Cmd+R) and its inspector callbacks for reload, the paused overlay and (on iOS) emulated media assert the main queue, so drive `start`, surface creation and reload from main, or serialize them with it.

**Design rule:** State that must survive a reload (bundle URL, module registry, inspector target, delegates, surfaces) goes on `RCTHost`; anything that touches the runtime, the JS thread or the presenter goes on `RCTInstance` and dies with it. Never cache an instance, presenter, scheduler or invoker across `hostDidStart:`.

## Plugging into the C++ core

Cross-platform behavior lives in `ReactCommon`, and Objective-C++ supplies what only the platform has, still a large share: drawing and view properties (`RCTViewComponentView.mm` alone is over 2,000 lines), scrolling, text input, TextKit measurement, image loading and networking.

- **`platform/ios` implementations.** A shared header declares a C++ class and `platform/ios/` supplies its `.mm`: `ImageManager.mm` keeps an `RCTImageManager` in `void *self_` with `__bridge_retained`, `TextLayoutManager` wraps `RCTTextLayoutManager`, `HostPlatformColor.mm` maps colors, and `RuntimeExecutorSyncUIThreadUtils.mm` replaces the shared synchronous-access utilities ("Deadlock hazards"). The build, not the source, selects the directory.
- **Services cross as type-erased objects in the `ContextContainer`.** `-[RCTInstance _start]` inserts `RCTImageLoader`, `RCTEventDispatcher`, `RCTBridgeModuleDecorator` and `RCTBridgeProxy` wrapped with `wrapManagedObject`, and the `RuntimeScheduler` as a `weak_ptr`. `ImageManager.mm` builds on the `RCTImageLoader` entry, so Fabric's images and `Image.prefetch` share one loader. `wrapManagedObject` (`ReactCommon/react/utils/ManagedObjectWrapper.h`, compiled only when both `__OBJC__` and `__cplusplus` are defined) turns one ARC retain into a `shared_ptr<void>`, so "there is no need to think which exact `__bridge ***` qualifier we should use" (`f4fd1831daf`), and the object is released on whichever thread drops the last reference. Before core inserts its entries, the instance hands the container to an `RCTContextContainerHandling` (`-[RCTHost setContextContainerHandler:]`, `RCTHost+Internal.h`); `insert` keeps an existing key, so an entry added there wins.
- **Runtime hooks.** `ObjCTimerRegistry` implements `PlatformTimerRegistry` over `RCTTiming`, `RCTHermesInstance` is the `JSRuntimeFactory`, and `RCTInstance` forwards memory warnings to `handleMemoryPressureJs` and JS errors to `ExceptionsManager` (`runtime.md`).

**Design rule:** Give a shared C++ class its iOS behavior through a `platform/ios` implementation, not `#if __APPLE__` in shared code, and hand an Objective-C service to C++ as a `ContextContainer` entry wrapped with `wrapManagedObject`. The last C++ reference can drop on any thread, so an object that must be released on main needs its own hop there.

## Threads on iOS

The thread model is in `runtime.md`. On iOS:

- **The main queue** runs UIKit, component views and all mounting, surface attach and detach, host lifecycle and reload, main-queue module setup, the inspector `HostTarget`'s work, and animation frames (`animation.md`). `RCTExecuteOnMainQueue` runs a block inline on the main queue and `dispatch_async`es it otherwise; `RCTIsMainQueue()` checks the queue, "not to be confused with the main thread"; `RCTAssertMainQueue()` and `RCTAssertNotMainQueue()` state the contract in code.
- **The JS thread**, `com.facebook.react.runtime.JavaScript`, is an `NSThread` at user-interactive QoS with a run loop that `RCTMessageThread` feeds (one `@autoreleasepool` per task) and `RCTDisplayLink` ticks for timers (`event-loop.md`), until teardown releases `RCTJSThreadManager`. `host:didInitializeRuntime:` runs there, and "accessing the runtime from any other thread is prohibited" (`RCTHost.h`). Main borrows the runtime for synchronous events and renders while the JS thread is parked (`runtime.md`, `event-loop.md`), and synchronous TurboModule methods run inline on whichever thread holds it.
- **Module queues** run the asynchronous methods of ObjC modules (`native-modules.md`).

Work reaches the JS thread through the instance's executors and `CallInvoker` (`runtime.md`); a module that synthesizes `dispatchToJSThread` gets a block that goes through the buffered runtime executor. `-[RCTJSThreadManager dispatchToJSThread:]` posts straight to the message thread, outside the event loop, and only teardown uses it.

## Deadlock hazards

Synchronous events and rendering borrow the runtime on the main thread (`executeSynchronouslyOnSameThread_CAN_DEADLOCK`, `event-loop.md`), so every synchronous hop from the JS thread to main is a deadlock candidate: "if any of those js -> ui sync calls happen concurrently with a synchronous render, the application will deadlock" (Ramanpreet Nara, `05a61e81610`). The mitigations, in order of preference:

1. **Don't hop: capture UIKit state before JavaScript runs.** `-[RCTInstance _start]` creates the modules listed with `unstableRequiresMainQueueSetup` in `codegenConfig.ios.modules` on main and warms `RCTScreenSize`, `RCTScreenScale` and `RCTSwitchSize` there, and the JS thread waits on a semaphore in `loadScript`'s `beforeLoad` until that block has run (its cost is in `native-modules.md`). A synchronous dispatch "can deadlock react native", and an asynchronous one "could lead to flickery rendering" (`061174c150a`).
2. **Go async** when the result isn't needed now: `dispatch_async` to main, or a private queue for a system API that blocks internally (`RCTBadgeCountQueue` in `Libraries/PushNotificationIOS/RCTPushNotificationManager.mm`).
3. **Otherwise, `RCTUnsafeExecuteOnMainQueueSync`.** On main it runs inline; elsewhere it goes through the main queue coordinator (`unsafeExecuteOnMainThreadSync`, `ReactCommon/runtimeexecutor/platform/ios/ReactCommon/RuntimeExecutorSyncUIThreadUtils.mm`), which posts the block as a UI task that main runs from a dispatched drain block or, if main is blocked waiting for the runtime, from inside that wait. It rescues only that wait: a main thread blocked on a lock, a semaphore or a condition variable isn't pumped (the lock shapes below). A raw `dispatch_sync(dispatch_get_main_queue(), …)` bypasses the coordinator, and then "react native can still deadlock" (`3af66fd4239`); on tvOS, `RCTUnsafeExecuteOnMainQueueSync` itself falls back to `dispatch_sync`.

Two lock shapes recur:

- **A lock held across a call that can wait for main.** `-[RCTComponentViewFactory _registerComponentIfPossible:]` runs on the JS thread and may build a legacy interop descriptor, which can create a view manager that requires main-queue setup, while main may be waiting for the factory's lock in `createComponentViewWithComponentHandle:`; so "Only the map writes take the lock" (`RCTComponentViewFactory.mm`). `RCTTurboModuleManager` likewise creates a module that requires main-queue setup through a synchronous hop to main while other lookups of it wait on its `ModuleHolder` (`native-modules.md`); a lookup from main in that window deadlocks.
- **A lock held across a call that notifies observers or re-enters JavaScript.** `-[RCTInstance invalidate]` clears `_valid` under `_invalidationMutex` but suspends the presenter outside it, because suspending "notifies surface observers, which can call callFunctionOnJSModule and deadlock on the same mutex" (teardown order: `runtime.md`). `RCTTriggerReloadCommandListeners` (`React/Base/RCTReloadCommand.m`) still holds its non-recursive listener lock while posting `RCTTriggerReloadCommandNotification` and calling every listener, so registering a reload listener from inside a reload (creating an `RCTHost` on main does) deadlocks.

Core's own JS-thread waits on main sit at the instance's edges, when none of its surfaces can render: the semaphore before the bundle runs, and teardown, where `-[RCTTurboModuleManager invalidate]` runs each module's `invalidate` on its method queue and waits up to 10 seconds.

**Design rule:** Name the thread of every new method and callback. Never block main on JavaScript outside the coordinated primitives, and never block the JavaScript thread on main except through `RCTUnsafeExecuteOnMainQueueSync`, preferring state captured at setup. Never hold a lock across a call that can wait for main, notify observers or re-enter JavaScript. Pin a threading contract with an XCTest in `packages/rn-tester/RNTesterUnitTests/`, like `RCTInstanceInvalidationTests.mm`, and run it with `yarn test-ios`, since OSS CI doesn't run that target and every OSS build excludes `ReactCommon/react/runtime/iostests/` (`MainQueueCoordinatorTests`, `RCTInstanceTests`; `testing.md`).

## The Objective-C module surface

How modules are found, created and called is in `native-modules.md`; these are the Objective-C contracts.

- **`RCTBridgeModule` is still the protocol every ObjC module adopts**, now mostly a list of capabilities a module requests by `@synthesize`: `moduleRegistry`, `bundleManager`, `callableJSModules`, `launchOptions`, `performanceLogger` and `viewRegistry_DEPRECATED` (set by `RCTBridgeModuleDecorator`), `dispatchToJSThread` and `surfacePresenter` (set by `RCTInstance`), and `callInvoker` (set by `RCTTurboModuleManager`).
- **`RCTBridge` is a compile-time type; `RCTBridgeProxy` is the runtime object.** `RCTBridge`'s methods are no-ops, but a module that synthesizes `bridge` receives an `RCTBridgeProxy`, an `NSProxy` set by KVC because the property is readonly. It forwards the common bridge calls to bridgeless services, with a "Please migrate to …" warning only when `RCTSetTurboModuleInteropBridgeProxyLogLevel` turns warnings on (off by default), and hands out the raw runtime, which Expo and Reanimated still call for (`cf7f3f39251`). `RCTBridgeProxy` itself is not deprecated; the `bridge` property is, silently (`RCT_DEPRECATED`, Status).
- **`RCT_EXPORT_MODULE` does two jobs, which "have diverged"** (`373385efc93`): `+load` registration and `+moduleName`, now optional because module providers find classes without it. The registration is read by the interop layers, the native view config binding and, unless `RCT_REMOVE_LEGACY_MODULE_INTEROP` is defined, `RCTTurboModuleManager`'s last class lookup, even with `RCTEnableTurboModuleInterop` off: it is how a module with a custom JS name that no provider lists is found (`native-modules.md`). With both interop layers compiled out, the macro emits only `+moduleName`.
- **Registration.** Core modules define `Class RCTXxxCls(void)` and are listed in checked-in maps "@generated by an internal plugin build system" (`React/CoreModules/CoreModulesPlugins.mm`, `Libraries/*/RCT*Plugins.mm`); the OSS factory consults only the core map, and the rest resolve by `NSClassFromString`. A core module (`React/CoreModules/RCTAppState.mm`) keeps a pure Objective-C header, conforms to its codegen'd spec protocol in a class extension in the `.mm`, and returns the generated JSI class from `getTurboModule:`. App and library modules come from codegen's `RCTModuleProviders` (`codegenConfig.ios.modulesProvider`, which also lets a Swift app register a pure C++ module) or the delegate's `getTurboModule:jsInvoker:`.

**Design rule:** A module asks for each service by synthesizing its property (`moduleRegistry`, `callInvoker`, `dispatchToJSThread`), never through `bridge`, and is found through codegen's module providers (a plugin map, for core), never through `+load` registration, which `RCT_EXPORT_MODULE` may not emit.

## Legacy architecture on iOS

The cross-platform timeline is in `change-management.md` (status: SKILL.md, Active seams). The Objective-C legacy implementation (`RCTCxxBridge`, Paper's views, the `RCTUIManager` implementation) was deleted in 0.87. The switches that remain:

| Switch | Set by | What it does at the pin |
|---|---|---|
| `RCT_REMOVE_LEGACY_ARCH` | `scripts/react_native_pods.rb` (project-wide), `Package.swift` | guards the shared C++ bridge (`ReactCommon/cxxreact`'s bridge classes, `ReactCommon/jsiexecutor`, `RuntimeScheduler_Legacy`) and three Apple declarations: the deprecated `RCTReactNativeFactory.bridge`, and `RCTTimingCls` and `RCTSurfacePresenterBridgeAdapter`, which have no implementation |
| `RCT_REMOVE_LEGACY_MODULE_INTEROP` | environment variable → project-wide define with CocoaPods; React Native's own targets in `Package.swift` | removes `RCTInteropTurboModule` and `RCTEnableTurboModuleInterop` (`native-modules.md`) |
| `RCT_REMOVE_LEGACY_COMPONENT_INTEROP` | same | removes the view interop and the native view config binding that `RCTInstance` installs under `useNativeViewConfigsInBridgelessMode` (`components.md`); with the module macro also set, `RCT_EXPORT_MODULE` stops registering from `+load`, and `RCT_EXPORT_METHOD` and `RCT_EXTERN_*` disappear |
| `RCT_NEW_ARCH_ENABLED` | podspecs (`React-RCTAppDelegate.podspec` among them), `install_modules_dependencies`, `scripts/spm/scaffold-package-swift.js` | read by no core source; kept, like `RCTIsNewArchEnabled()`, for libraries that still branch on it |

The removal ran in stages that kept consumers compiling: the opt-out was ignored while "all the functions are still there, even if they are unreachable" (`83e6eaf693f`); compile-out macros kept the public types ("RCTBridge: interface kept around", `fb1a4d7aa2f`); the Objective-C they guarded was deleted; and the stubs are pruned one API at a time. What is left, in every build: `RCTBridge`, `RCTRootView`, `RCTSurface` and `RCTUIManager` as stubs with no-op methods, `RCTBridgeProxy`, an empty `RCTBridgeDelegate` that the factory delegate protocol still adopts, `RCTAppDelegate`, seven `RCTRootViewFactoryConfiguration` blocks "written but never read" and kept deprecated "since external clients still set them" (`7839a58668c`), and `customizeRootView:(RCTRootView *)`, which receives an `RCTSurfaceHostingProxyRootView` cast to the stub type. Some deprecations are silent: `bridge` and `methodQueue` carry `RCT_DEPRECATED` (`ReactApple/Libraries/RCTFoundation/RCTDeprecation/Exported/RCTDeprecation.h`), which warns only under `RCT_DEPRECATED_DECLARATIONS` (Status).

**Design rule:** Retire an Apple API in this order: deprecate it with `__deprecated_msg`, which always warns, and move first-party callers off it; keep the declaration, as a stub or forwarded through `RCTBridgeProxy`, while anything outside the repository compiles against it; delete it when no known consumer reads it. An empty in-repo search proves nothing: deleting `enqueueJSCall:` broke `@react-native-firebase/app`'s community nightly build and was restored (`aedc2e739ab`), and pruning commits name the consumers they keep (Expo, Reanimated, Skia and the macOS fork in `cf7f3f39251`; Swift callers of `RCTBridge.current()` in `b53ee7f855f`).

**Design rule:** A macro that changes a public header is defined for the whole project: "The macros gate declarations in the public `RCTBridge.h` / `RCTBridgeModule.h`, so the define is applied to the whole project" (`b933d18177c`). With the prebuilt `React.xcframework`, whose defines are fixed, such a macro prunes only the headers the app compiles against (`build.md`). Put behavior changes behind runtime feature flags, and keep macros for removing dead code and for compile modes (`RCT_DEV`, `RCT_DEV_MENU`, `RCT_DEBUG` in `RCTDefines.h`; `TARGET_OS_*`).

## Objective-C++, Swift and headers

Swift reaches React Native only through Objective-C and C, because, in the 0.77 post's words, "The interoperability between Swift and C++ is not mature nor stable, yet."

- **Keep C++ out of every header Swift can reach.** Put C++ ivars in the `@implementation` block or a class extension in the `.mm`, and guard C++-only conformances with `#if defined(__cplusplus)`, as `RCTReactNativeFactory.h` does. The `React` umbrella stays plain Objective-C ("no header in React's umbrella reaches a stable API guard when compiled as Objective-C", `e6ebdc37949`), and only headers that reach no unguarded C++ join the prebuilt's `React` module (`build.md`). `RCTHost.h` and `RCTInstance.h` are Objective-C++ in the C++ "for frameworks" tier (`public-api.md`), out of Swift's reach.
- **Hand C++ objects to Swift as opaque C handles.** `JSRuntimeFactoryRef` is a `void *` created by `jsrt_create_hermes_factory()` and destroyed by `js_runtime_factory_destroy`; `RCTRootViewFactory` owns each one through a `shared_ptr` with that deleter and asks for one per instance, so `createJSRuntimeFactory` must return a fresh pointer on every call. Headers that need only the handle redeclare the identical typedef rather than import the C API header.
- **Annotate nullability completely** (`NS_ASSUME_NONNULL_BEGIN`/`END` plus explicit `nullable`). Nullability is part of the Swift signature, and changing it breaks overriders: once `methodQueue` became nonnull, "Swift overrides must be declared as `DispatchQueue` rather than `DispatchQueue!`" (`08f96fefe47`). Where ecosystem implementations disagree, the declaration stays unannotated, as `+moduleName` does.
- **Swift lives in its own target behind an Objective-C wrapper.** SwiftPM requires it: "an individual target can't mix Swift with C-family languages" (Apple's rule, quoted in PR #52495). Core's only Swift is `ReactApple/RCTSwiftUI`, a `@MainActor` class owning a `UIHostingController`, which `RCTViewComponentView` uses through the plain Objective-C `RCTSwiftUIWrapper` under `enableSwiftUIBasedFilters`. In that review, Riccardo Cipolleschi held that a "completely new paradigm (SwiftUI)" should go through "some kind of process, like RFC or similar, with somebody at Meta championing it."
- **A Swift module or view needs an Objective-C++ adapter.** `RCTComponentViewProtocol` and `getTurboModule:` use C++ types, so a Swift implementation sits behind an Objective-C++ class that React Native creates, which owns the Swift object and forwards to it (the "Adapter pattern" of the website's `turbo-modules-with-swift.md`).
- **Headers are self-contained and namespaced.** Include `<React/X.h>`, not a bare `<X.h>`, and import what defines the macros you use (usually `RCTDefines.h`): clang submodules don't share macros, so an umbrella's import order can't supply them (`90c303fafb9`). Name internal category headers `X+Internal.h` or `X+Private.h` to keep them out of the umbrella and the API snapshot. `RCTFoundation`'s README is stricter: "Headers cannot contain C++".
- **Objective-C++ idioms.** Wrap a C++ member with no default constructor in `std::optional` ("Objective-C++ classes cannot have instance variables without default constructors", `RCTFabricSurface.mm`), and hold Objective-C objects weakly in C++ containers and in lambdas that can outlive them.
- **App-extension and scene safety.** Use `RCTSharedApplication()` (nil in app extensions) and `RCTKeyWindow()`, never `UIApplication.sharedApplication` or `delegate.window`.

**Design rule:** Every header a Swift app can import compiles as plain Objective-C with complete nullability. Put Swift in a separate target behind an Objective-C wrapper, pass C++ objects across as opaque handles with C functions, and don't depend on Swift–C++ interop.

## Other Apple platforms

- **tvOS** is handled in core: `#if !TARGET_OS_TV` compiles out what tvOS lacks (`UISwitch`, `UIRefreshControl`, keyboard notifications, `UIPasteboard`, the status bar), and the view layer carries tvOS focus support. But React Native's podspecs declare iOS only (`sdks/hermes-engine/hermes-engine.podspec` also lists macOS, tvOS and visionOS) and `Package.swift` iOS and Mac Catalyst (a slice of the prebuilt core; guard it with `TARGET_OS_MACCATALYST`), so an OSS tvOS app uses the community react-native-tvos fork.
- **macOS** (react-native-macos) and **visionOS** (react-native-visionos) are forks that merge core, and core keeps them mergeable: APIs shaped for forks ("there are forks of RN without this parameter", `Libraries/Image/RCTImageURLLoader.h`), APIs a fork reads kept, third-party dependencies prebuilt for macOS, tvOS and visionOS. Core's little macOS-only code (the `TARGET_OS_OSX` branches of `RCTAnimatedModuleProvider.mm`, `MacOSSwitchShadowNode.mm`) is compiled by no OSS build.

**Design rule:** Guard platform-unavailable UIKit APIs with `TARGET_OS_*` (or `@available` listing tvOS) rather than letting tvOS and the forks diverge, and keep platform-specific implementations in separately named files that the build selects.

## Reviewing an Apple-platform change

1. Which thread runs each new method and callback? Does any path block main on JavaScript, or JavaScript on main outside `RCTUnsafeExecuteOnMainQueueSync`? Is a lock held across a call that can wait for main, notify observers or re-enter JavaScript?
2. Does new state belong to the host (survives reload) or the instance (dies with the runtime)? Is anything cached across `hostDidStart:`?
3. Does an integration change work for AppDelegate, SceneDelegate and brownfield hosts, as a forwarded optional delegate method with a default? What does a second factory see of new process-wide state?
4. Can Swift import every header it touches: no unguarded C++, complete nullability, namespaced includes, self-contained macros?
5. Does core reach app or library classes only through the dependency provider, a delegate or `NSClassFromString`, tolerating absence?
6. Does it hold with the prebuilt `React.xcframework` and SwiftPM, not only a source CocoaPods build, with behavior behind runtime flags and macros only removing dead code (`build.md`)?
7. For a removal: deprecated with `__deprecated_msg` first, kept for known consumers, community nightlies green?
8. Does it compile out cleanly on tvOS and in app extensions?

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| `RCTReactNativeFactory` with an `RCTDefaultReactNativeFactoryDelegate` subclass | default | none; release level `Stable` unless `initWithDelegate:releaseLevel:` names another |
| SceneDelegate entry points (`startReactNativeWithModuleName:inWindow:…connectionOptions:`) | default | none, since 0.88; `private/helloworld` uses them; one scene, with `UIApplicationSupportsMultipleScenes` false |
| App delegate lifecycle without a scene manifest | legacy | still supported (`RCTKeyWindow()` falls back to `delegate.window`); apps built with the iOS 27 SDK need UIScene |
| `RCTAppDelegate` | being removed | `__attribute__((deprecated))` since 0.79, saying it "will be removed in a future version"; still works, and nothing in the repository uses it |
| `RCTDependencyProvider`, codegen's `RCTAppDependencyProvider` | default | not enforced: the factory's nil check compiles only under `USE_OSS_CODEGEN`, which nothing defines |
| Main queue coordinator behind `RCTUnsafeExecuteOnMainQueueSync` | default | none; tvOS uses `dispatch_sync` |
| `RCT_NEW_ARCH_ENABLED`, `RCTIsNewArchEnabled()` | legacy | the macro is forced to `1` by CocoaPods (`=0` only warns); the function always returns `YES` |
| `RCT_DEPRECATED` | gated | warns only under `RCT_DEPRECATED_DECLARATIONS` (`0` unless defined), which no OSS build sets |
| `RCTHostRuntimeDelegate`, `host:didReceiveJSErrorStack:…` | legacy | deprecated; the runtime delegate merged into `RCTHostDelegate` in 0.84 |
| SwiftUI-based filters (`ReactApple/RCTSwiftUI`) | experimental | `enableSwiftUIBasedFilters`: default `false`, stage `canary`, purpose `experimentation`, expected `true`; on with the `Canary` and `Experimental` release levels |
| tvOS code paths | gated | `TARGET_OS_TV`; tvOS is not a declared OSS platform |

## Direction

- **Integration through the factory, on the scene lifecycle.** The factory in 0.78, `RCTAppDelegate` deprecated in 0.79, SceneDelegate entry points and the template moved to them in 0.88, driven by the iOS 27 SDK's UIScene requirement. Build integration on `RCTReactNativeFactory` and its delegate, and window lookups on `RCTKeyWindow()`.
- **Finish the legacy removal, interop last.** Stubs are pruned against named consumers and community nightlies, and the interop layers go after them. Build on `RCTHost`, the module registry and `CallInvoker`, never on `RCTBridge` or `RCTBridgeProxy`.
- **Swift-friendly, not Swift-based.** A Swift template (0.77), Swift-safe headers and nullability passes, the runtime factory's C API, `modulesProvider` for C++ modules from Swift apps (0.79), a plain Objective-C umbrella; Swift in core is one wrapped target. Shape new API as Objective-C with complete nullability and C handles.
- **Fewer synchronous hops to main.** The coordinator under `RCTUnsafeExecuteOnMainQueueSync`, main-queue setup in place of hops, and repeated fixes for locks held across main waits or re-entry into JavaScript (`RCTComponentViewFactory`, `-[RCTInstance invalidate]`). New code captures UIKit state at setup or dispatches asynchronously.
- **Binary distribution freezes compile-time choices.** The prebuilt `React.xcframework`, which SwiftPM also consumes, fixes defines per configuration (`build.md`). New behavior switches are runtime feature flags; macros only remove dead code.
