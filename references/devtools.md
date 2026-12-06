# DevTools: the inspector and debugger stack

This reference covers React Native's debugging stack: `jsinspector-modern`'s targets, sessions and agents and their thread, how the JS engine plugs in, the device ↔ proxy protocol and `@react-native/dev-middleware`, the CDP surface, network inspection, tracing, React DevTools over CDP, the dev-server endpoints the app depends on, and debug-build gating; "Fusebox" in identifiers is React Native DevTools' codename. Paths are relative to `packages/react-native/` unless they start with `packages/` (the repository root); `jsinspector-modern/` abbreviates `ReactCommon/jsinspector-modern/`, `ReactAndroid/…/` abbreviates `ReactAndroid/src/main/java/com/facebook/react/`, `jni/` abbreviates `ReactAndroid/src/main/jni/react/`, and `RCTHost.mm` is in `ReactCommon/react/runtime/platform/ios/ReactCommon/`. The host and instance lifecycle, the executors and JS error handling are in `runtime.md`; `RuntimeScheduler` in `event-loop.md`; the Performance APIs that feed traces in `web-apis.md`; the build systems in `build.md`; the flag system in `change-management.md`; how the C++ tests run in `testing.md`; Metro's `/hot`, `/symbolicate` and bundle URLs in the `metro-architecture` skill.

## The pipeline

```
React Native DevTools (packages/debugger-frontend in packages/debugger-shell, or a browser); VS Code; agents
        │  WS /inspector/debug?device=…&page=…          plain CDP, one socket per session
        ▼
inspector proxy (Node)            packages/dev-middleware/src/inspector-proxy/{InspectorProxy,Device}.js
        │  WS /inspector/device?device=…&name=…&app=…&profiling=…     one socket per app instance
        │  {event: getPages | connect | disconnect | wrappedEvent, payload: {pageId, sessionId, wrappedEvent}}
        ▼
InspectorPackagerConnection (C++)   jsinspector-modern/InspectorPackagerConnection.cpp
   the platform supplies the WebSocket and a scheduler            [inspector thread]
        │  IInspector::connect(pageId) → HostTarget::connect
        ▼
HostTargetSession → HostAgent ── NetworkIOAgent, TracingAgent, EmulationAgent
        │                 └──── InstanceAgent → RuntimeAgent → RuntimeAgentDelegate (Hermes CDPAgent)
        │                                                      │  RuntimeExecutor → RuntimeScheduler task
        ▼                                                      ▼  [JS thread]
FrontendChannel (any thread) → RemoteConnection::onMessage → scheduleSendToPackager   [inspector thread]
```

Four ideas explain most of the design:

1. **The debug target is the host, not the runtime.** A session attaches to the `HostTarget` of a `ReactHost`; instances and runtimes register beneath it, so a debugger stays connected, with its breakpoints, across reloads.
2. **Targets and agents live on one thread.** They run on the inspector thread, reach JavaScript only through the instance's `RuntimeExecutor`, and hop back through executors that drop work once their target is gone.
3. **Speak CDP as Chrome does, and keep the proxy dumb.** The backend follows Chrome's semantics, puts React Native concepts in a `ReactNativeApplication` domain, and declares capability flags that switch off the proxy's rewriting once the device can do the job.
4. **One debugging stack, many clients.** The older debuggers are gone (Status); VS Code and agents attach to the same backend as additional sessions.

## Targets, sessions and agents

In the vocabulary of `jsinspector-modern/CONCEPTS.md`, a **Target** is a debuggable entity, its **Delegate** the integrator's implementation behind it, and its **Controller** the narrow interface (a friend class) it gives its agents; a **Session** is one frontend connection; an **Agent** handles a subset of CDP for one target in one session, and an **Agent Delegate** plugs per-session engine logic into one. Targets are named after React Native concepts, not browser ones:

| Target | Mirrors | Created by | Per-session agent |
|---|---|---|---|
| `HostTarget` | `ReactHost` (`RCTHost`, `ReactHostImpl`, ReactCxxPlatform's `Inspector`) | the integrator, once per host: `HostTarget::create(delegate, inspectorExecutor)`, then `getInspectorInstance().addPage(...)` | `HostAgent`, with `NetworkIOAgent`, `TracingAgent` and `EmulationAgent` |
| `InstanceTarget` | `ReactInstance`, recreated on reload | `HostTarget::registerInstance`, one at a time | `InstanceAgent` |
| `RuntimeTarget` | the `jsi::Runtime` | `InstanceTarget::registerRuntime(delegate, executor)`, one at a time | `RuntimeAgent`, wrapping the engine's `RuntimeAgentDelegate` |

**Ownership runs one way.** `InspectorPackagerConnection` owns the sessions (as `ILocalConnection`s); a session owns its `HostAgent` and `SessionState`; each agent owns its child agent. Targets hold their sessions and agents weakly (`WeakList`), except the two private sessions a `HostTarget` owns itself (`HostCommandSender`, `HostRuntimeBinding`), which its destructor releases first. Every target destructor asserts that the rest are gone (`HostTarget`'s asks "Did you call getInspectorInstance().removePage()?"), and every delegate must outlive its target (`jsinspector-modern/HostTarget.h`).

**Reload keeps the session.** On reload the host unregisters the runtime and then the instance (`ReactInstance::unregisterFromInspector`), destroying their agents, and registers new ones. The `HostTarget` and its sessions persist, and `HostTargetSession::setCurrentInstance` builds fresh agents from `SessionState` (`jsinspector-modern/SessionState.h`): enabled domains, `Runtime.addBinding` subscriptions, `Page.addScriptToEvaluateOnNewDocument` scripts, buffered console notices, and the engine's opaque exported state (Hermes's carries breakpoints), which the dying `RuntimeAgentDelegate` exports and the next one receives. Each new `RuntimeAgent` reinstalls the bindings and replays the scripts. That is what the `nativePageReloads` capability promises the proxy, and every in-tree host registers with it. A host that is destroyed and recreated is a new page, and its sessions end.

**Inspector setup precedes user code only on iOS.** With a host target, `ReactInstance` feeds its `RuntimeScheduler` through `bufferedRuntimeExecutorThatWaitsForInspectorSetup`, which holds the scheduler's loop until the instance and runtime are registered on the inspector thread. `RuntimeTarget::create` requires that the executor's "queue should be empty when RuntimeTarget is constructed", so that `installGlobals` (the native `console`, the session and tracing observers, `__NETWORK_REPORTER__`, `__notifyFastRefreshComplete`) and the replayed bindings and scripts run before user code. iOS constructs the instance on the main thread, so the registration runs inside the `ReactInstance` constructor. Android posts it to the UI thread while `ReactHostImpl` schedules `initializeRuntime` and the bundle from its background thread without waiting, and the scheduler orders that setup and the bundle only by deadline (`event-loop.md`), so the bundle can run first. Derived from the code, not reproduced; no test pins either order.

**Design rule:** Put state that must outlive a reload in `SessionState`, or in the agent delegate's exported state for engine state; anything on an instance or runtime agent dies with it. Host-level features (reload, overlays, screenshots, network, tracing) belong to `HostTarget` and `HostAgent`; anything that needs JSI goes through `RuntimeTarget`, and engine work through `RuntimeTargetDelegate` and its agent delegates, an API "intended strictly for the use case of integrating with a JS engine, not for adding any other framework-level CDP functionality" (`adec8d303b3`).

**Design rule:** Tear down in reverse order of creation, on the inspector thread: unregister the runtime, then the instance, then `removePage` (which ends every session), then destroy the `HostTarget`, as `jni/runtime/jni/JReactHostInspectorTarget.cpp`'s destructor does by posting the last two steps to the inspector executor. Work that must precede user code goes through `RuntimeTarget` setup, and must not assume the bundle is queued after it.

## Threads, and how a message reaches JavaScript

The **inspector thread** is whatever the integrator's executor runs on: the main queue on iOS and the UI thread on Android (both run the work at once when already there), a dedicated `TaskDispatchThread` in ReactCxxPlatform. Every target, session, agent and `SessionState` method runs there ("The constructor, destructor and all public methods must be called on the same thread", `jsinspector-modern/HostAgent.h`), with documented exceptions: `HostTarget::sendCommand` hops onto the executor, the tracing entry points take `tracingMutex_` because "the Host could report frame timings from any arbitrary thread", and a `FrontendChannel` may be called from any thread. The platform's WebSocket must deliver `IWebSocketDelegate` callbacks on the inspector queue, and it reports `didOpen` asynchronously (`jsinspector-modern/WebSocketInterfaces.h`; the comment on `connectWebSocket` that says otherwise is stale).

A request flows down synchronously on the inspector thread: `InspectorPackagerConnection` → `ILocalConnection::sendMessage` → `HostTargetSession`, which parses it → `HostAgent::handleRequest`. `HostAgent` handles what it owns, then offers the request to `NetworkIOAgent`, `TracingAgent`, `EmulationAgent` and `InstanceAgent` → `RuntimeAgent` → `RuntimeAgentDelegate`, in that order, and the first that claims it answers. `HostAgent` records domain `enable` and `disable` in `SessionState` and passes them down for their side effects, sending the OK itself only if nothing below answered; an unclaimed request is MethodNotFound.

Crossing to the JS thread is the agent delegate's job: it "must perform any synchronization required" (`jsinspector-modern/RuntimeAgentDelegate.h`). `HermesRuntimeAgentDelegate` keeps `Log.*` and `Network.*` for React Native's agents and forwards the rest to Hermes's `CDPAgent`, which queues each command both on the `RuntimeExecutor` and as an interpreter interrupt, whichever runs first, so the debugger is served while JS is busy or paused; `Runtime.evaluate` goes only through the executor (Hermes code; `JsiIntegrationTest`'s `CDPAgentReentrancyRegressionTest` pins the ordering). That executor is `ReactInstance::getUnbufferedRuntimeExecutor()`, an `ImmediatePriority` `RuntimeScheduler` task, so code evaluated from the console is a real event-loop task whose microtasks drain (`event-loop.md`). The instance's base executor keeps the `JSRuntime`, which owns the `RuntimeTargetDelegate`, alive for every scheduler task, meeting the delegate's lifetime requirement (below); posting to the `MessageQueueThread` directly bypasses it ("actively unsafe", `396475a26d2`). Responses and events go up through the session's `FrontendChannel`, which holds the remote connection weakly; `scheduleSendToPackager` sends each on the inspector thread, or drops it if the session has ended or been replaced.

JavaScript reaches targets and agents only through host functions that `RuntimeTarget` installs (the `PerformanceTracer` singleton also receives `performance.mark` and `measure` from `PerformanceEntryReporter`, `web-apis.md`). They hop to the inspector thread with `executorFromThis()`, a `ScopedExecutor` that does nothing once its target is gone, which "avoids the footgun of accidentally/nondeterministically moving `shared_ptr`s (and destructors!) to a different thread/queue" (`d4468fb1e4b`). Where the JS thread needs an answer synchronously (the `console` methods, `createDevToolsRequestId`), `tryExecuteSync` (`jsinspector-modern/ScopedExecutor.h`) runs the callback on the JS thread, then sends its `shared_ptr` back to the inspector executor so the target is never destroyed there. Such code touches only the `RuntimeTargetDelegate`, which must remain valid "for as long as the JS runtime is executing any code" (`jsinspector-modern/RuntimeTarget.h`), and atomics such as `threadSafeDomainStatus_`.

**Design rule:** Never call a target, agent or `SessionState` method off the inspector thread, and never touch the `jsi::Runtime` outside the instance's `RuntimeExecutor`. From JS, hop with `executorFromThis()`; read synchronously only through `tryExecuteSync`, and only thread-safe members. Gate expensive JS-thread work on a cheap atomic check (`isDomainEnabled`, `PerformanceTracer::isTracing()`).

**Design rule:** Anything a `jsi::HostFunction` captures can be destroyed on the Hermes GC thread, copies of the inspector executor included, so it must be safe to destroy on any thread (`HostTarget::create`'s note; Android wraps the Java executor in `SafeReleaseJniRef`).

## Where the code lives

| Piece | Where | Owns |
|---|---|---|
| CDP backend | `jsinspector-modern/`, with `cdp/`, `network/` and `tracing/` as separate libraries | targets, agents, sessions, the device side of the proxy protocol, console, tracing, network CDP |
| Engine integration | `ReactCommon/hermes/inspector-modern/chrome/`; `jsinspector-modern/FallbackRuntimeTargetDelegate.h` for engines without CDP | `Debugger`, `Runtime`, `HeapProfiler`, the console cache and the sampling profiler, through Hermes's `CDPDebugAPI` and `CDPAgent` |
| Host integrations | iOS `RCTHost.mm`, `React/Inspector/`, `React/DevSupport/`; Android `JReactHostInspectorTarget.cpp`, `ReactAndroid/…/devsupport/`; `ReactCxxPlatform/react/devsupport/` | WebSockets, the inspector executor, reload, overlays, screenshots, frame timings, network I/O for `loadNetworkResource` |
| Network reporting | `ReactCommon/react/networking/NetworkReporter.h` | the one interface platform networking calls |
| Proxy, launcher, dev server | `packages/dev-middleware`; `packages/community-cli-plugin/src/dev-server/` | device registry, CDP relay, `/json`, `/open-debugger`, serving the frontend; the other endpoints in "The dev server contract", the origin guard, key commands |
| Frontend and shell | `packages/debugger-frontend`, a build of `react/react-native-devtools-frontend` synced by the repository root's `scripts/debugger-frontend/sync-and-build.js`, so UI changes land in that repository; `packages/debugger-shell` (Electron, fetched as a DotSlash binary) | the UI |
| Tests | `jsinspector-modern/tests/` (gtest; `JsiIntegrationTest` runs against Hermes and a generic engine); `packages/dev-middleware/src/__tests__/` | both ends of the protocol; OSS CI runs the C++ suites one process per test case because registered `HostTarget`s leak between suites (`testing.md`) |

The C++ core exists so there is one implementation: platforms implement delegates and do I/O and UI, and hold no CDP logic. There is one `InspectorPackagerConnection`, in C++, and `InspectorPackagerConnectionDelegate` (a WebSocket factory and a scheduler) is its only per-platform seam. The integration headers (`HostTarget.h`, `RuntimeTarget.h`, `RuntimeAgentDelegate.h`, `InspectorInterfaces.h`, `InspectorPackagerConnection.h`) are in the C++ API's frameworks tier, for integrations outside this repository; `HostAgent.h` and `NetworkReporter.h` are private (`public-api.md`). `dev-middleware` is framework-agnostic: `createDevMiddleware` returns a connect handler and WebSocket endpoints, with `unstable_` hooks for tool launching, custom CDP message handlers and experiments, so the Community CLI and Expo compose the same pieces.

**Design rule:** New CDP behavior goes in `jsinspector-modern`. A platform action it needs becomes a `HostTargetDelegate` virtual with a safe default (`captureScreenshot` returns `nullopt`, `loadNetworkResource` throws `NotImplementedException`), implemented in each host that can support it; never a pure virtual, which breaks every integration outside the repository. The defaults are load-bearing: ReactCxxPlatform implements no screenshots, emulated media or tracing delegate, and only Android implements `unstable_onPerfIssueAdded`. A platform UI action that should affect debugging (the paused overlay's resume button) is a `HostCommand`, which `HostCommandSender` sends as CDP over a private session, so every connected client sees the same effect.

## The device ↔ proxy protocol

The spec is `packages/dev-middleware/src/inspector-proxy/__docs__/README.md`; the device side is `jsinspector-modern/__docs__/InspectorPackagerConnection.md`. One WebSocket per app instance carries every page and session: the proxy polls `getPages`, sends `connect` and `disconnect` with a proxy-assigned `sessionId` (a UUID per debugger socket), and both ends wrap CDP in `wrappedEvent`. The proxy requires `sessionId` on device messages; the device still accepts the legacy single-session form. A page takes several sessions whenever the `enableStandaloneFuseboxShell` experiment is on; with it off, the proxy keeps one debugger per page, because "the old browser-based flow requires the proxy to keep enforcing the single-session UX" (`f04659972c0`).

- **Logical device ID.** Each platform hashes a stable identity with SHA-256. The spec requires it to be unique per app, device and concurrent instance (MUST) and stable across launches (SHOULD): the proxy uses it to hand open sessions to a reconnecting device (`Device.dangerouslyRecreateDevice`), and `/open-debugger?device=` uses it to find the app that asked.
- **Lifecycle.** A device that cannot accept a `connect` answers `disconnect`. Removing a page disconnects its sessions and tells the proxy, which closes each debugger socket with `[PAGE_REMOVED]`; close reasons are part of the contract with the frontend's disconnect dialog. The device reconnects with exponential backoff, and the proxy terminates a device that stops answering its pings.
- **Capabilities.** A page declares `nativePageReloads`, which `/open-debugger` requires of every target but the proxy's legacy synthetic page, and `nativeSourceCodeFetching`, which every in-tree host leaves false: loading large source maps through `IO.read` was slow and disconnected Android sockets (`516428771d4`). So for every in-tree app the proxy rewrites device-relative URLs in `Debugger.scriptParsed`, `Debugger.setBreakpointByUrl` and console call frames (an emulator's `10.0.2.2` becomes a host the frontend can reach), serves `Debugger.getScriptSource` by fetching from Metro, and answers `Network.loadNetworkResource` with an error so that the frontend fetches for itself; the spec's note that new implementations "may ignore" its legacy section holds for no in-tree target. Debug bundle URLs carry `excludeSource=true&sourcePaths=url-server`, so source maps point at sources on Metro instead of embedding them.
- **Security.** The debugger socket accepts only the server's own origin or a local hostname; the dev server refuses other cross-origin HTTP requests, and `/message` relays a client's `reload` or `devMenu` broadcast only from this machine, with no `Origin` or an allowed one (`packages/community-cli-plugin/src/dev-server/createMessageSocket.js`).

**Design rule:** Don't add CDP rewriting to the proxy. Implement the behavior on the device and, if older targets need it, gate a proxy fallback on the absence of a capability flag ("A capability flag disables a specific feature/hack in the Inspector Proxy layer", `d75fc992a28`). Treat message fields and close reasons as protocol: add, don't change. Put new dev-server routes behind the origin guard.

## The CDP surface

`HostAgent` owns `Page.reload` (→ `HostTargetDelegate::onReload`), `Page.captureScreenshot`, `Page.addScriptToEvaluateOnNewDocument`, `Overlay.setPausedInDebuggerMessage` (passed to the delegate; a session that disconnects while showing the overlay hides it only if no other session still shows it), `Runtime.addBinding` and `removeBinding` (accepted before a runtime exists, and kept in session state), and the `ReactNativeApplication` domain, whose `enable` replies with `metadataUpdated` (app, device, integration name, `unstable_isProfilingBuild`, …) and whose other events are `systemStateChanged`, `traceRequested` and `unstable_fastRefreshComplete` (when `Libraries/Utilities/HMRClient.js` calls `__notifyFastRefreshComplete`). `Network.*`, `IO.*`, `Tracing.*` and `Emulation.setEmulatedMedia` (`prefers-color-scheme` only) belong to the host-level sub-agents; `Debugger`, `Runtime` and the `HeapProfiler` behind the Memory panel are the engine's.

`console` is implemented natively in `RuntimeTarget` (`jsinspector-modern/RuntimeTargetConsole.cpp`), with `console.timeStamp` and `console.createTask`, so it works "independently of the polyfill shipped in RN, including very early during JS execution" (`305c2811cf9`); Hermes keeps a bounded cache of recent messages that each new session receives. The polyfill (`packages/polyfills/console.js`) replaces it and calls through to it in `__DEV__`, and `__FUSEBOX_HAS_FULL_CONSOLE_SUPPORT__` is set only when the engine reports console support. React DevTools runs over CDP too: `react-devtools-core` sends through the `__CHROME_DEVTOOLS_FRONTEND_BINDING__` binding and receives through `global.__FUSEBOX_REACT_DEVTOOLS_DISPATCHER__` (`Runtime.evaluate`), and because bindings are session state the connection survives reloads (`Libraries/Core/setUpReactDevTools.js`, `src/private/devsupport/rndevtools/`). `HostAgent` also identifies its client: a session that enables `Runtime` before `ReactNativeApplication` is told it is "an unsupported debugging client", so a third-party client avoids the notice, and gets host metadata and any stashed background trace, by enabling `ReactNativeApplication` first.

**Design rule:** Implement a capability with Chrome's CDP method and Chrome's semantics, bug for bug by default (`RuntimeAgent::notifyBindingCalled`; `TracingAgent`: "This matches Chrome's behavior"), and say so at the handler where React Native deliberately diverges (`Runtime.removeBinding` "diverges slightly from V8"). Use `ReactNativeApplication` only for concepts CDP lacks; its `unstable_` prefix for experimental fields is loosely kept. New tooling that needs the runtime is a CDP client, or a private local session like `HostRuntimeBinding`, not a new side channel.

## Network inspection

Data flows one way, from the platform networking layer. JavaScript allocates a request ID and records the initiator stack with `global.__NETWORK_REPORTER__?.createDevToolsRequestId()` (the `RCTNetworking` modules in `Libraries/Network/`, `Libraries/WebSocket/WebSocket.js`), and native makes a UUID when no `RuntimeTarget` installed that global (`web-apis.md`, "Networking and binary data"); native networking (`Libraries/Network/RCTNetworking.mm`, `React/CoreModules/RCTInspectorWebSocketReporter.mm`, `ReactAndroid/…/modules/network/NetworkEventUtil.kt`, `WebSocketModule.kt`) reports each step to `NetworkReporter`. In every build it keeps resource-timing data for `PerformanceResourceTiming` (`web-apis.md`); under `REACT_NATIVE_DEBUGGER_ENABLED` it also emits CDP `Network.*` events through `NetworkHandler` to every session that enabled the domain, and `Resource*` events to `PerformanceTracer`. Response bodies stay in a bounded buffer for `Network.getResponseBody`.

Coverage is whatever calls the reporter: `fetch` and `XMLHttpRequest` through the Networking module, and WebSockets (`fuseboxWebSocketEventsEnabled`), on both platforms. `<Image>` loads are not reported: iOS's `RCTImageLoader` creates its tasks with `networkTaskWithRequest:`, which bypasses the reporter calls in `RCTNetworking`'s `sendRequest:`, and Android's Fresco fetcher has no hook. A networking stack that replaces React Native's reports through the same interface, on Android through the `@UnstableReactNativeAPI` `InspectorNetworkReporter`; Expo runs its own Network panel (Status).

`NetworkHandler`, `NetworkReporter`, `PerformanceTracer` and `ConsoleTaskOrchestrator` are process-wide singletons, like the `IInspector` page registry, so network and trace events cannot be attributed to a host. Under `fuseboxAssertSingleHostState`, once a second host has registered in the process lifetime (`InspectorSystemState::registeredHostsCount` never decreases, so a recreated host counts twice), `Network.enable` and `Tracing.start` fail, and `ReactNativeApplication.systemStateChanged` tells each frontend as it enables that domain.

**Design rule:** Report network events through `NetworkReporter`, never to `NetworkHandler` directly, from every path that moves the bytes; a path that skips it is invisible. Don't add process-global state for a CDP feature: scope it to a target and route it through that target's agents, the stated direction for `NetworkHandler`. Existing code doesn't do this consistently: `ConsoleTaskOrchestrator` is a singleton because "Native modules don't have access to ReactInstance object" (`98be2d2f922`), and that reach is what a host-scoped design has to supply.

## Tracing

`PerformanceTracer` (`jsinspector-modern/tracing/PerformanceTracer.h`) buffers Chrome-format trace events while `isTracing()` is true: user timings, `console.timeStamp`, network `Resource*` events, and event-loop tasks and microtasks from an `EventLoopReporter` scope in `RuntimeScheduler_Modern`, which compiles to nothing without `REACT_NATIVE_DEBUGGER_ENABLED` (Build gating). The engine adds JS sampling profiles (Hermes, for the `JavaScriptSampling` category), and the host adds frame timings and screenshots through `HostTargetTracingDelegate` and `HostTarget::recordFrameTimings`.

A recording belongs to the `HostTarget`, not to a session. `HostTargetController::startTracing` creates a `HostTargetTraceRecording`, which allocates a tracing agent for each target, and new ones as instances and runtimes register, so a trace spans reloads and needs no session. There are two modes:

- **CDP**: `Tracing.start` and `Tracing.end` from a session, refused while that session has `Debugger` enabled, and stopped if the session that started it ends. JS observes this mode through `__TRACING_STATE_OBSERVER__`, and LogBox clears and stays silent so it doesn't distort the trace.
- **Background**: started by the host, with a rolling window and no session; only Android's Perf Monitor V2 uses it (Status). A CDP start replaces it, and a stopped background trace goes, after `traceRequested`, to every session that has enabled `ReactNativeApplication`, or is stashed until one does.

Traces go out as size-capped `Tracing.dataCollected` chunks, because OkHttp closes an Android WebSocket whose send queue passes 16 MiB (`ReactAndroid/…/devsupport/CxxInspectorPackagerConnection.kt` holds back sends to stay under it).

**Design rule:** Start and stop recordings only through `HostTarget` or `HostTargetController`, and give a new target or data source a tracing agent bound to the recording's lifetime, not a session's. Platform data from other threads enters through `HostTarget`'s mutex-guarded entry points, as frame timings do.

**System traces.** `ReactCommon/reactperflogger/` holds Perfetto SDK data sources that compile only with `WITH_PERFETTO`, which no OSS build defines; its `FuseboxTracer` is deprecated in favor of `PerformanceTracer`. OSS builds still reach the platform tracer: while a trace records, C++ `TraceSection`s become ATrace sections on Android and `os_signpost` intervals on Apple (`ReactCommon/cxxreact/TraceSection.h`), and Android's `Systrace` sections go to `androidx.tracing.Trace`, so a Perfetto capture that traces the app (`atrace_apps`) shows the main thread and `mqt_v_js` together. JS adds no sections of its own in OSS: `Libraries/Performance/Systrace.js` calls a `nativeTraceBeginSection` hook that nothing installs, and user timings reach `ReactPerfettoLogger` (`PerformanceEntryReporter`), which needs `WITH_PERFETTO` or `WITH_FBSYSTRACE`.

## The dev server contract

| Endpoint | Served by | Client and purpose |
|---|---|---|
| `GET /status` | `community-cli-plugin` | finding a running Metro (`packager-status:running`, `X-React-Native-Project-Root`) |
| `GET /<entry>.bundle?…` | Metro | the bundle, as `multipart/mixed` progress, then the code |
| WS `/message` | `community-cli-plugin` | protocol version 2: `reload` and `devMenu` from the terminal (`r`, `d`) or `/reload`, plus custom handlers |
| WS `/hot` | Metro | Fast Refresh, through `metro-runtime`'s `HMRClient` |
| WS `/inspector/device`, `/inspector/debug`; `/json*`; `POST /open-debugger` | `dev-middleware` | DevTools (`j` in the terminal, Dev Menu "Open DevTools") |
| `POST /symbolicate`; `/open-stack-frame`, `/open-url` | Metro; `community-cli-plugin` | LogBox stack traces; editor and browser links |

`packages/community-cli-plugin/src/dev-server/runDevServer.js` composes them by passing both middleware stacks and their WebSocket endpoints to `Metro.runServer`. iOS details, build flags and examples are in `React/DevSupport/__docs__/`.

- **Two sockets.** The app opens `/message` (iOS `RCTPackagerConnection`, Android `JSPackagerClient`) and `/inspector/device` (`RCTInspectorDevServerHelper`, `CxxInspectorPackagerConnection`). Different build flags compile them in: a profiling build has the DevTools socket and no `/message`.
- **Logs.** `Libraries/Core/setUpDeveloperTools.js` still sends every console call over `/hot`, which dev servers other than the Community CLI keep streaming.
- **LogBox and the debugger console.** Whenever the engine reports full console support (`__FUSEBOX_HAS_FULL_CONSOLE_SUPPORT__`), LogBox drops warnings, session or not: with no session it shows a one-time "Open debugger to view warnings." notice, and it clears its warnings once a session with both `Runtime` and `Log` enabled appears (`__DEBUGGER_SESSION_OBSERVER__`). Error routing is in `runtime.md`.

**Design rule:** The app and the dev server ship together but run as separate processes whose versions need not match, so treat every endpoint above as a protocol: add query parameters and message fields compatibly, and never block the app's main thread on the dev server (`+[RCTBundleURLProvider isPackagerRunning:]` can block its caller for up to 8 s, which is why an async variant exists).

## Build gating

- **Debug.** `REACT_NATIVE_DEBUGGER_ENABLED` gates React Native's backend, and `REACT_NATIVE_DEBUGGER_ENABLED_DEVONLY` code that ships only in dev builds (the React DevTools runtime settings modules). Both are defined per target in debug builds: by each target's CMake file (Debug or `REACT_NATIVE_DEBUG_OPTIMIZED`), by `scripts/cocoapods/utils.rb` for `:debug`, by `Package.swift`, and by Buck at Meta. The engine has its own define, `HERMES_ENABLE_DEBUGGER`, set the same way for the Hermes targets; without it `HermesRuntimeTargetDelegate` uses `FallbackRuntimeTargetDelegate`, which has no `Debugger` domain. With the define, `InspectorFlags::getFuseboxEnabled()` is true unconditionally.
- **Release.** Without the define, `HostAgent::Impl` is a stub that answers nothing and `NetworkReporter` skips CDP, while the bindings and integration points stay compiled in: "the Fusebox subsystem is always loaded/bound, but can fork to an empty implementation" (`f94dbb30ee2`). `getFuseboxEnabled()` reads `fuseboxEnabledRelease`, and while that is off no host creates a `HostTarget` or a page, and no inspector socket opens (Android `ReleaseDevSupportManager`; iOS `RCT_ENABLE_INSPECTOR` off).
- **Profiling builds** (iOS `REACT_NATIVE_DEBUGGER_MODE_PROD`, Android `ReactBuildConfig.UNSTABLE_ENABLE_FUSEBOX_RELEASE` and `PerftestDevSupportManager`) open only the DevTools connection and report `profiling=true`; the backend still needs `REACT_NATIVE_DEBUGGER_ENABLED` to answer.
- **Flags** are read through `InspectorFlags` (C++, with JNI and Kotlin mirrors), which logs an error once if a value changes during the process; it warns rather than pins.

**Design rule:** Gate debugger-only code at the narrowest point (an `Impl` stub or an `#ifdef REACT_NATIVE_DEBUGGER_ENABLED` region) and keep bindings and integration points compiled in; read a new inspector flag through `InspectorFlags`, and treat it as fixed for the process: the existing ones are "global and should not be changed across React Host lifetimes". The define is set per target in four build systems, Buck primary at Meta, so a region in a target missing from the OSS lists compiles to its stub in open source while working internally, as has happened more than once (`08747460760`); `EventLoopReporter` is in that state at the pin (derived from the code, not reproduced). Add the define to CMake, CocoaPods and `Package.swift` for every target you gate, and keep a header's layout the same with and without it, as `HostAgent.h`'s pimpl does (`jsinspector-modern/tracing/EventLoopReporter.h` does not).

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| `jsinspector-modern` backend with Hermes's `CDPAgent` | default | Debug builds only: `REACT_NATIVE_DEBUGGER_ENABLED` and `HERMES_ENABLE_DEBUGGER`, defined per target |
| CDP backend in release and profiling builds | gated | `fuseboxEnabledRelease`: false, stage `none`, purpose `release`, expected true, set by no OSS provider; the profiling-build switches are off in OSS (`UNSTABLE_ENABLE_FUSEBOX_RELEASE` is false in `ReactAndroid/build.gradle.kts`) |
| WebSocket events in the Network panel | default | `fuseboxWebSocketEventsEnabled`: true, stage `stable` |
| Frame timings and screenshots in traces | default | `fuseboxFrameRecordingEnabled`: true, stage `stable` |
| `Page.captureScreenshot` | default | `fuseboxScreenshotCaptureEnabled`: true, stage `stable` |
| Single-host assertion | default | `fuseboxAssertSingleHostState`: true, stage `stable`, purpose `operational` |
| Standalone DevTools shell (Electron, browser fallback), and several sessions per page in the proxy | default | `dev-middleware` experiment `enableStandaloneFuseboxShell`: true; the device always accepts several sessions |
| Event-loop task and microtask trace events | gated | `REACT_NATIVE_DEBUGGER_ENABLED` on the tracing library, which no OSS build system defines (derived from the code, not reproduced) |
| Native trace sections in system traces (ATrace, `os_signpost`, `androidx.tracing`) | default | None; `WITH_PERFETTO` (both platforms) and `WITH_FBSYSTRACE` (Android) take precedence where a build defines them |
| Background tracing, Perf Monitor V2 and its Dev Menu trace items (Android only) | experimental | `perfMonitorV2Enabled`: false, stage `none` |
| Performance issues and live interaction metrics | experimental | `perfIssuesEnabled`, `cdpInteractionMetricsEnabled`: false, stage `none` |
| External element inspection (`__EXTERNAL_INSPECTION__`) | default | `externalElementInspectionEnabled` (JS only): true, stage `none` |
| RedBox 2.0 | experimental | `redBoxV2IOS`: false, stage `none`; `redBoxV2Android` (false, stage `none`) is read by no Android code |
| Device-side source fetching (`Network.loadNetworkResource`, `IO.read`) | gated | `nativeSourceCodeFetching` capability, false in every in-tree host |
| Proxy support for pre-0.87 targets (synthetic page, reload emulation, `vm`), and the device's single-session mode | legacy | None; the proxy requires `sessionId`, sent since 0.85 |
| Metro log streaming over `/hot` | being removed | The app always sends; Community CLI `start --client-logs` (deprecated, off); other dev servers stream by default |
| Expo's Network panel | experimental | `dev-middleware` experiment `enableNetworkInspector`: false, with `unstable_customInspectorMessageHandler` |
| `XHRInterceptor`, `WebSocketInterceptor` | legacy | `@deprecated` since 0.84, in favor of CDP `Network` |
| `FuseboxTracer` | legacy | `@deprecated`; goes with `FuseboxPerfettoDataSource` |
| Remote JS debugging (0.79), Flipper (0.74), the legacy Hermes inspector and the old `ReactCommon/jsinspector`, the standalone `react-devtools` socket (0.87), the Element Inspector's Perf and Network tabs (0.84), `rn_inspector.html` | removed | None; don't rebuild them |

## Direction

- **One debugging stack, built on CDP.** Older debuggers and side channels give way to CDP (Status), and new DevTools features land as CDP methods and events in `jsinspector-modern`. Build debugging features as targets, agents and delegate methods there, not as an in-app panel or a second transport.
- **The proxy shrinks to a relay.** Capability flags turn its rewriting off per target, its support for older targets narrows (PR #60291), and device-side source fetching is the step that remains. Build behavior on the device behind a capability flag.
- **CDP as an API for many clients, agents included.** Multiple sessions (0.85: "React Native DevTools, VS Code, and AI agents") and `Page.captureScreenshot`, added to "Improve agent verification / user feedback during AI sessions" (`77332d275d1`). Build on standard CDP methods with Chrome's semantics, correct with several sessions attached.
- **Host-scoped state instead of singletons.** Thread-safe domain bookkeeping in `RuntimeTarget` is "a first step towards breaking up the `NetworkHandler` singleton" (`aa685408a2c`); the single-host assertion is the stopgap. Build on target and agent state, and solve native code's missing path to its host rather than adding a singleton.
- **Dev-server endpoints move into React Native's packages.** The dev server no longer needs the CLI at runtime, and moving `/message` and its siblings on into `dev-middleware` is stated intent (`evolution.md`). Put new framework-neutral endpoints in `dev-middleware`.
- **Performance tooling centers on DevTools.** Host-owned recordings, frame timings with screenshots and background traces feed the Performance panel, and Perf Monitor V2 hands its trace to it. Add performance data as a tracing agent or `PerformanceTracer` events.
