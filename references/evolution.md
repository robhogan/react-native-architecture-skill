# Evolution: why the architecture is shaped this way, and where it says it is going

This reference is the record behind SKILL.md's principles and Direction: what the original bridge architecture was and why it was replaced, what each New Architecture piece was built to fix (in its authors' words), the dated rollout, the boundary between core and frameworks, the team's stated principles and the tradeoffs it accepted, where the code deliberately breaks its own rules, stated intent that has no code at the pin, and public sources that disagree with the code. Use it to recognize legacy code on sight, to read the blog, RFCs and website against the code, and to check a design against what the rewrite set out to remove. Mechanisms live in the subsystem references; the status of in-flight mechanisms lives in SKILL.md's Active seams and in each reference's Status table, not here. Paths are relative to `packages/react-native/`.

## The original architecture and its four problems

From 2013 until the New Architecture, JavaScript and native talked over one bridge that was, in Sophie Alpert's words, "asynchronous, serializable, and batched" (blog, 2018-06-14). Concretely:

- JS queued calls and flushed them in batches: `Libraries/BatchedBridge/MessageQueue.js` (`enqueueNativeCall`, `flushedQueue`, `MIN_TIME_BETWEEN_FLUSHES_MS = 5`), still in the tree.
- Arguments and results crossed as JSON-compatible values (`folly::dynamic` in `ReactCommon/cxxreact`), never as references to native objects.
- Rendering was a list of mutations: React Native "was designed to return a single JSON message that lists mutations to perform, like `[["createView", attrs], ["manageChildren", ...]]`".
- The shadow tree, Yoga integration and view flattening were implemented once per platform: `UIManagerModule`, `UIImplementation`, `ReactShadowNodeImpl` and `NativeViewHierarchyOptimizer` on Android, `RCTUIManager` and `RCTShadowView` on iOS. Flattening existed only on Android.
- Native modules were listed in packages, created eagerly, introspected by reflection at runtime, and lived and died with the bridge as singletons (RFC 0011).
- JavaScriptCore was the engine, and Remote JS Debugging ran the bundle in desktop Chrome over a WebSocket, which worked only because nothing was synchronous.

The design bought flexibility and a free main thread ("the main thread was never blocked for rendering updates or handling native module function calls, since all work was done on a background thread", 2024). The team named its costs:

1. **Async-only.** "An asynchronous bridge means you can't integrate JavaScript logic directly with many native APIs expecting synchronous answers." Layout could not be read synchronously, so `onLayout` followed by `setState` painted a wrong frame first (blog, 2024-10-23).
2. **Batched.** "A batched bridge that queues native calls means it's harder to have React Native apps call into functions that are implemented natively."
3. **Serialized.** "A serializable bridge means unnecessary copying instead of directly sharing memory between the two worlds"; serialization "quickly became a bottleneck, especially for frequent updates or large objects" (2024).
4. **One mutable UI tree.** The old architecture "kept a single copy of the UI using the native hierarchy, and mutated that copy in place, layout could only be computed on a single thread" (2024). That ruled out interruptible, multi-priority rendering: "All of these problems meant that it was not possible to properly support React's concurrent features."

RFC 0011 added the module system's own problems: startup cost that grew with the number of registered modules whether or not they were used, no check that JS and native agreed on a module's shape (a real risk with over-the-air updates), and singletons bound to a bridge that brownfield apps started and stopped. The era's workarounds show the constraint: Animated's native driver (2017) exists because "The Animated API was designed with a very important constraint in mind, it is serializable", so the whole animation graph could be shipped to native once instead of crossing the bridge every frame.

**Design rule:** A new cross-boundary mechanism must not bring back what the rewrite removed: mandatory serialization of large or frequent data, async-only access for a caller that needs an answer now, a single mutable UI tree, or eager global initialization.

## What each New Architecture piece was for

| Piece | Public origin | What it was for, in its authors' words | At the pin |
|---|---|---|---|
| JSI | `e337bcafb0b` (2018-10-18, Marc Horowitz), with a JSC implementation in `a23fb1a22c5` | "This will help abstract the JS engine from React Native"; let the community "bring their own JavaScript VMs" (roadmap, 2018-11-01) | Delivered. All JS access goes through `jsi::Runtime`; engines plug in through `JSRuntimeFactory` (`runtime.md`) |
| Fabric | React's renderer `c7ed03a95c8` (2018-01-30); C++ core `0ee03178a02` (2018-02-23, Kevin Gozali), `4cda0df2e51` (2018-03-18, Valentin Shergin) | A new threading model, "async rendering capabilities … to allow multiple rendering priorities", synchronous calls for high-priority updates (2018); shadow nodes "designed to be "const-first"" (`c6234558458`) | Delivered: immutable shadow trees and render, commit, mount; the only renderer (`fabric.md`, `mounting.md`) |
| TurboModules | `acc2ed24887` (2018-12-26, Kevin Gozali), `e6f7d69428a` (2019-01-14, Parashuram N) | RFC 0011: lazy, typed modules whose shape is known at build time instead of found by reflection | Delivered: lazy, typed, sync-capable modules; unmigrated modules run through interop (`native-modules.md`) |
| Codegen | `5ed749e1b25` (2019-02-07) | Typed JS specs as the contract: "cross-boundary type errors are one of the most common sources of crashes in cross-platform apps" (2024) | Delivered for modules and components (`codegen.md`) |
| Bridgeless | `4e7155ee533` (2019-06-10, Emily Janzer, `RN$Bridgeless`); code published 2023-04 | "our vision is to fully sunset the bridge" (0.73); "faster startup … better error reporting" (2024) | Delivered. `CatalystInstanceImpl` and `RCTCxxBridge` are deleted; the bridge's C++ in `ReactCommon/cxxreact` remains (`runtime.md`) |
| Event loop | `RuntimeScheduler` `eb13baf2a68` (2021-04-08, Samuel Susla: "A coordinator of work between native and React"), RFC 0744 (2023-12, Rubén Norte) | First "to prepare infrastructure for Concurrent Mode" (`9b3c12dc87f`), then predictable ordering and web semantics: real microtasks, effects and layout before paint | Delivered: "Bridgeless == Event Loop!" (`0883207e447`) (`event-loop.md`) |
| Hermes | `d7f5153cd8d` (2019-07-25, shipped with 0.60) | Startup, size and memory "even on mass-market devices"; its Hades GC was built "for Fabric", because synchronous JS on the UI thread makes GC pauses visible (2021) | Hermes V1 is the only in-core engine (`runtime.md`) |
| Interop layers | `74608ee4abb` (2019-10-03, Samuel Susla), `25b88e0f52b` (2023-05, Ramanpreet Nara), `748d674dd54` (2024-01, Nicola Corti) | Let unmigrated view managers and native modules run on the New Architecture | Still in the tree (status: SKILL.md, Active seams) |

Did the code deliver? Mostly, and in the order the 2018 post promised. Synchronous access exists as JSI calls, `RuntimeScheduler::executeNowOnTheSameThread` and synchronous layout reads (`getBoundingClientRect` in `useLayoutEffect`). React's concurrent features (transitions, Suspense, automatic batching) work only on this architecture, which is why React 18 (0.69) shipped with concurrent features limited to it and React 19's concurrent features never reached the legacy one. View flattening reached iOS "for free" from the shared C++ core. Lazy module and host component initialization shipped. The 2018 "cross-language stack traces" exist only in a narrow form: a TurboModule exception reaches JS with the native stack as the error's `cause` (synchronous calls on iOS; synchronous calls and promise rejections on Android; `convertNSExceptionToJSError`, `convertThrowableToJSError`, first added in `f05d202813a`, 2023). The 2018 goal of incorporating native navigation and native list components (`UICollectionView`, `RecyclerView`) "without complex hacks" has no dedicated core integration; it rests on the general capabilities (synchronous layout, surfaces), and the closest primitive is `unstable_VirtualView`, whose native side reports each item's visibility mode relative to its scroll container.

## Timeline

### 2013 to 2017: one asynchronous bridge

- **2013**: the project starts with a single asynchronous, serializable, batched bridge.
- **2015-03-26**: open source for iOS ("bringing modern web techniques to mobile"); Android follows on 2015-09-14.
- **2016 to 2017**: the bridge's limits are worked around, not fixed: Animated's native driver serializes the animation graph to native (2017-02-14).

### 2018 to 2021: rebuilding inside Meta

- **2018-01 to 2018-03**: Fabric starts. React's Fabric renderer is synced (`c7ed03a95c8`), a C++ `FabricUIManager` lands (`0ee03178a02`), then "const-first" shadow nodes and the new shadow tree (`c6234558458`, `4cda0df2e51`).
- **2018-06-14**: "State of React Native 2018" announces the rearchitecture: a new threading model, async rendering, a lighter bridge.
- **2018-08**: RFC 0013 extracts the CLI ("Facebook does not use the CLI provided with React Native").
- **2018-10-18**: JSI lands in open source with a JSC implementation (`e337bcafb0b`, `a23fb1a22c5`).
- **2018-11-01**: the open-source roadmap: Lean Core, open JSI, "Facebook uses the same public API as open source", semantic versioning at 1.0.
- **2018-12 to 2019-01**: TurboModules published (`acc2ed24887`, `e6f7d69428a`); RFC 0011.
- **2019-02-07**: Codegen moves into `packages/react-native-codegen` (`5ed749e1b25`).
- **2019 H1**: Lean Core moves WebView, NetInfo, AsyncStorage, the CLI and the website out; Haste is removed.
- **2019-06-10**: `RN$Bridgeless` (`4e7155ee533`): bridgeless work starts.
- **2019-07**: Hermes for Android with 0.60 (`d7f5153cd8d`). Then 0.61 Fast Refresh (2019-09), 0.62 Flipper by default (2020-03), 0.64 Hermes on iOS (2021-03).
- **2019-10**: the first interop: legacy view managers rendered in Fabric (`74608ee4abb`).
- **2020-07-17**: the team principles post.
- **2021-04 to 2021-05**: `RuntimeScheduler` (`eb13baf2a68`, `9b3c12dc87f`).
- **2021 H1**: the New Architecture runs "all React Native mobile products in the Facebook app … over 1000 surfaces" (blog, 2021-08-19).
- **2021-08-26**: the many-platform vision: desktop with Microsoft, VR with Reality Labs.
- **2021-10-26**: the plan to make Hermes the default, with Hades.

### 2022 to 2024: rolling out to open source

- **2022-03**: 0.68, New Architecture opt-in (`newArchEnabled`, `RCT_NEW_ARCH_ENABLED`, `8d652fba4ce`), the working group and migration guide.
- **2022-05 to 2022-09**: RFC 0480 (monorepo), RFC 0496 "React DOM for Native" (Strict DOM, Nicolas Gallagher), RFC 0508 (native artifacts to Maven).
- **2022-06**: 0.69, React 18 with concurrent features only on the New Architecture; Hermes built with every release.
- **2022-09**: 0.70, Hermes default (`a7db8df2076`, `1115bc77db1`).
- **2022-12**: W3C Pointer Events, experimental.
- **2023-01**: 0.71, TypeScript template and types in the repo; Android artifacts from Maven Central.
- **2023-03 to 2023-05**: RFC 0607 (DOM traversal and layout APIs); the bridgeless runtime is published; RFC 0641 (decouple Flipper).
- **2023-06**: 0.72, the renderer interop layer.
- **2023-09**: `jsinspector-modern` forked (`a04a91838f4`), the backend of the new DevTools.
- **2023-12**: 0.73, bridgeless opt-in with the module interop layer; experimental new debugger; Flipper integration and Remote JS Debugging deprecated. RFC 0744 (event loop). Android API snapshot (`82652f89cde`).
- **2024-01**: `ReactNativeFeatureFlags` (`705c675d518`); automatic Fabric interop (`748d674dd54`).
- **2024-02**: RFC 0759 (frameworks).
- **2024-04**: 0.74, bridgeless by default under the New Architecture (`fe337f25be6`), event loop by default under bridgeless (`87b73a0bad2`), Yoga 3.0, Flipper removed. RFC 0894 (deep imports).
- **2024-05-16**: the New Architecture is declared beta.
- **2024-06-25**: "Use a framework to build React Native apps": Expo is the recommended framework.
- **2024-08**: 0.75, the template and `init` leave core.
- **2024-10-23**: 0.76, New Architecture by default and "ready for production use" (`b9f3186ee63`); React Native DevTools stable; the CLI dependency dropped.
- **2024-11**: RFC 0836 (extract JSC).

### 2025 to 2026: one architecture, then subtraction

- **2025-01**: the event-loop opt-out is deleted (`82cc465645d`); 0.77 ships CSS props for the New Architecture only; calling `pod install` directly prints a deprecation notice (`e3def00d7a9`).
- **2025-02**: 0.78, React 19, `RCTReactNativeFactory`, releases about every two months with fewer breaking changes. `@LegacyArchitecture` annotation (`3673725560e`).
- **2025-04**: 0.79, JSC moves to a community package; Remote JS Debugging removed. `ReactCxxPlatform`, a C++ host, is published.
- **2025-06**: the Legacy Architecture is frozen on 2025-06-02 (no fixes, no PRs, no release testing). 0.80 deprecates deep imports, adds the Strict TypeScript API opt-in and the `exports` field, prebuilds iOS third-party dependencies (experimental) and warns on legacy APIs.
- **2025-08**: 0.81 removes JSC from core and offers a precompiled iOS core (experimental). RFC 0929, an open proposal, publishes the removal plan.
- **2025-10**: 0.82, New Architecture only (`d5d21d06149`); DOM node APIs on refs (`2ad845ccb2f`); Hermes V1 experimental; Web Performance APIs in canary.
- **2025-12**: 0.83, React 19.2, DevTools Network and Performance panels and desktop app, IntersectionObserver in canary, Web Performance APIs stable; the first release with no user-facing breaking changes.
- **2026-02**: 0.84, Hermes V1 default (`f140c4906b2`), precompiled iOS core by default, iOS legacy code compiled out by default, the first public legacy classes removed (`LazyReactPackage`, `CxxModuleWrapper`, `BridgeDevSupportManager`, …). `CatalystInstanceImpl` follows in 0.85 (`0889f7d7741`).
- **2026-04**: 0.85, the shared animation backend (experimental at the time) and `@react-native/jest-preset`. On `main`, the Paper renderer is deleted (`2cb5a9de1be`) and EventTarget dispatch lands behind a flag (`d1a8a1f2a61`), both first released in 0.86.
- **2026-05 to 2026-06**: the Hermes V1 opt-out is removed (`0a5c8c6b4bb`); most guarded iOS legacy code is deleted outright (`86350ab9884`, 110 files deleted and about 16.8k lines; the C++ bridge in `cxxreact` stays behind the guard); the interop layers become compile-out-able (`3278f309e29`, `8b959b46ea6`); C++ stable API guards land (`6d3ebeacbf1`). 0.86: the repository moves to the `react` GitHub organization as React and React Native move to the React Foundation.
- **2026-08**: 0.87, the Strict TypeScript API by default and SwiftPM as an experimental alternative to CocoaPods; interop removal opt-in for OSS iOS lands on `main` (`b933d18177c`, first released in 0.88); RFC 1018 (C++ API tiers).
- **2026-10**: 0.88, EventTarget event dispatching by default (`31d33ce91b1`), once the React 19.3.0 renderer carried its half.
- **2026-11 to 2026-12**: the legacy dispatch flag is deleted (`9f40f16e518`); `a3d675034b4` turns the shared animation backend on in the OSS stable presets; 0.89 RCs remove the last architecture toggles from the app entry points and add `structuredClone`, `DOMException` and C++ strict-API opt-ins; on `main` on 2026-12-03, `Touchable*`, `ActionSheetIOS`, `PermissionsAndroid` and `ToastAndroid` are deprecated "as part of the effort to keep core lean" (PR #60424 and its siblings).

## Lean core and the framework boundary

Lean Core (2018 to 2019) moved WebView, NetInfo, AsyncStorage, the CLI and the website out "so they can receive better maintenance". RFC 0759 drew the line between core and frameworks for tooling (`public-api.md`, "Packages and the framework boundary"): "You're either using a React Native Framework or you're building your own React Native Framework". Since then the template and `init` (0.75), the CLI dependency (0.76), JSC (0.79 to 0.81) and the Jest preset (0.85) left core, `core-cli-utils` became private (RFC 1002), and a second Lean Core round deprecates platform-only APIs that have cross-platform replacements outside core ("It is Android only, and `react-native-permissions` is a better, cross-platform alternative", PR #60426, `2c31df8862d`), duplicates of core components (`Touchable*`, which `Pressable` covers), thin wrappers (`ImageBackground`, which composing `View` and `Image` replaces) and `DrawerLayoutAndroid` ("Use 'react-native-drawer-layout' instead"), aiming for "the smallest possible API surface that is not tied to any specific platform" (2024 summit).

**Design rule:** Before adding a component, module or tool to core, check RFC 0759's split and whether a community package already covers it; a platform-only prop on a cross-platform component needs a strong reason.

## The stated principles and their tradeoffs

The 2020 principles post ranks five principles; the 2018 roadmap and the 2021 many-platform post add the open-source and platform ones. How each shows up, and what it costs:

| Principle (source) | Where it shows in the architecture | Tradeoff the team accepted |
|---|---|---|
| Native Experience (2020) | Platform views; Hermes; lazy initialization | "native look-and-feel over cross-platform consistency", so per-platform props (`android_ripple`) that the second Lean Core round now wants to shrink |
| Massive Scale (2020) | Meta-first rollout; feature flags; "gradual adoption is a must" | Problems Meta doesn't have are left to the community; Hermes added Proxy "just for the community" (2021) |
| Developer Velocity (2020) | Fast Refresh, Hermes debugging over CDP, React Native DevTools, prebuilt binaries | Prebuilt iOS binaries can't be stepped into without extra symbols (0.81; `RCT_SYMBOLICATE_PREBUILT_FRAMEWORKS` in 0.83) |
| Every Platform (2020, 2021) | Shared C++ core; `platform/<name>` seams; out-of-tree platforms | First-party support covers only Android and iOS (RFC 0759); out-of-tree forks carry the cost of syncing |
| Declarative UI (2020) | React as the only programming model; the renderer comes from React's repository | Each release pins one React version (`Libraries/Renderer/README.md`) |
| Web alignment (open RFC 0496, RFC 0744) | DOM nodes, event loop, EventTarget, CSS, observers, performance APIs | Spec subsets with deviations; legacy layout bugs kept by default |
| Hermes design (2021) | Ahead-of-time bytecode, no JIT, Hades GC | No JIT, to avoid warm-up cost and binary and memory footprint; Hades trades throughput for pause time, which the team judged the right tradeoff |
| One architecture (0.80, open RFC 0929) | Freeze, then removal | "shipping two architectures with React Native is a huge challenge, which impacts runtime performance, app size and maintenance of our codebase" |
| Flow as the source language (2025) | Flow source, generated TypeScript types | "Flow offers us greater performance and greater strictness than TypeScript, including specific multi-platform support" |

Where the code deliberately breaks its own rules, for compatibility:

- Layout keeps known-incorrect behavior by default (`YogaLayoutableShadowNode::layoutTree` passes `YGErrataAll` as the default errata, and `resolveErrata` keeps it outside a `LayoutConformance` subtree); spec conformance is opt-in per subtree.
- The interop layers keep bridge-era APIs alive in a bridgeless runtime (`RCTEnableTurboModuleInterop` in `RCTRootViewFactory`, `useFabricInterop`).
- `src/react-private-interface.js` still exports `BatchedBridge` for React's synced `Libraries/Renderer/shims/ReactFabric.js`, which uses it only when `RN$Bridgeless !== true` (never, now).
- `react-native/unstable-internals-do-not-use` exists beside the Strict API as "a compatibility bridge", to be collapsed later.
- `exports["./Libraries/*"]` keeps runtime deep imports that the default types leave out (status: SKILL.md, Active seams).
- Android mounting still serializes props: `FabricMountingManager.cpp` turns each update's raw props (or their diff) into a `ReadableNativeMap` for the Java `ViewManager` setters, and the Android props flags (`enablePropsUpdateReconciliationAndroid`, `enableAccumulatedUpdatesInRawPropsAndroid`, `optimizedAnimatedPropUpdates`) shrink what crosses JNI rather than remove the copy.
- `ReactCommon/cxxreact`, the bridge's C++, survives behind `PrivateGuard.h`, and Android's `JavaModuleWrapper.cpp` still includes `cxxreact/Instance.h` (status: SKILL.md, Active seams).

## Stated intent with no code at the pin

Announced plans that the code at the pin does not yet carry. Treat them as intent, not mechanism: check the code before building on any of them.

- SwiftPM as the default in 0.89 with a CocoaPods opt-out and CocoaPods removed later (0.88 post), and source builds through SwiftPM "in the final version of the SPM package system" (RFC 0994). Neither `main` nor `v0.89.0-rc.5` makes the switch, RFC 0994's latest revision has "no deprecation date", and `scripts/spm` consumes only prebuilt XCFrameworks (status: SKILL.md, Active seams).
- Removing the legacy TypeScript types after 0.88 (0.87 post): `types_DEPRECATED` and the `react-native-legacy-deep-imports` condition are still in `main` and `v0.89.0-rc.5`.
- Removing runtime deep imports (RFC 0894 planned 0.82 "or later").
- "In the future, we will remove the bridge code completely" (2024): `cxxreact`, `MessageQueue` and `RCTBridge` remain.
- Removals that code comments schedule, overdue at the pin: `_requiresMainQueueSetup:` in `RCTTurboModuleManager.mm` still infers main-queue setup from a custom `init` or `constantsToExport` ("TODO(T65864302) Remove the following logic after TM 100% rollout"), though TurboModules have had no off switch since `b4a715ca1fe` and `01d55273bcf`; `TurboModule.h` and `TurboModuleBinding.h` keep `TurboModuleProviderFunctionType` and its `install` overload, marked "Remove after React Native 0.84 is released".
- `3b5ea13e9c7` says the `enableNativeEventTargetEventDispatching: () => true` getter it added to `src/react-private-interface.js` "can be removed once the renderer is synced from a React build that no longer reads the flag"; `130665250f5` made that sync (2026-12-02), and the getter remains.
- Web APIs for native modules (Microsoft's proposal) and treating all platforms equally through one C++ and JS interface (2024 summit).
- Static Hermes (JS-to-native compilation) and a JIT for Hermes V1 (0.82 post: "We are still testing these features"); the only code is `ReactInstance::loadScript` evaluating a Static Hermes unit when the runtime offers one (`runtime.md`, Engines).
- An `IRuntime2` JSI interface that inherits `IRuntime` and carries new functionality once JSI is cut stable, stated in the commit that added `IRuntime` (`d16e95dfdba`); there is no `IRuntime2` (`runtime.md`, JSI).
- Optional TurboModule methods on iOS through "a subclass approach" rather than `@optional`, which Riccardo Cipolleschi called the vision, though breaking for the ecosystem and in need of more discussion (comment on the unmerged PR #51636, 2025-08-12). Only Java gets default bodies for optional methods (`codegen.md`).
- Every Android view manager lazy by default, which Pieter De Baets called "definitely the direction we want" (review of the unmerged PR #59173, 2026-10-21); `BridgelessViewManagerResolver` still creates all the view managers of a package that isn't a `ViewManagerOnDemandReactPackage` at once (`android.md`).
- Yoga's CSS Grid: `26cef6414d9` ("CSS Grid 1/9") is the only part of its series at the pin, with grid types and the C API but no layout algorithm, and React Native parses no `display: grid` (`layout-text.md`).
- Moving `/message`, `/events` and `/reload` on into `dev-middleware`, "shared by CLI and Expo" (the description of PR #59663, `4ff10192b7b`, which moved them into `community-cli-plugin`, the only place they exist at the pin).
- Server-side rendering, listed as a Fabric benefit on the website, and a semver 1.0 (2018 roadmap).

## Sources that disagree with the code

- The website's "About the New Architecture" page still says the team is "working to make this the default" and documents an opt-out that 0.82 removed; its architecture pages (render pipeline, threading model, view flattening, cross-platform implementation) carry an "in active roll-out" banner.
- The website's render pipeline page says the commit phase's layout and tree promotion are "asynchronously executed on a background thread". React commits lay out and install the tree synchronously on the thread that runs React (`ShadowTree::tryCommit`, reached from `completeRoot`), and the background executor was deleted in 2024 (`8f98c58d384`).
- The website's layout measurements page says `measure` and `measureInWindow` return values "via an async callback"; `NativeDOM` calls the callback before it returns.
- The website's React Native DevTools page lists `<Image>` among the request sources the Network panel records, and WebSocket events among what it lacks "at launch"; neither platform reports image loads, and both report WebSocket events (`devtools.md`).
- The website's "How to Run and Write Tests" page still documents iOS integration tests run by `RCTTestRunner`, which `5238278e631` deleted with every test, since all of them needed the bridge (`testing.md`).
- The website's Bundled Hermes page still describes Hermes built by React Native's release, New Architecture apps on Android building Hermes from source and the `com.facebook.react:hermes-engine` coordinates; React Native consumes Hermes V1 by version, from Maven `com.facebook.hermes` and npm `hermes-compiler` (`build.md`).
- The website's `contributing/managing-pull-requests` page still describes pull requests imported into Meta's monorepo and synced back by ShipIt; since ShipIt's last sync on 2026-10-27, every commit on `main` is a GitHub-merged pull request (`change-management.md`).
- The website's Out-of-Tree Platforms page registers a platform through `rnpm.haste` (`providesModuleNodeModules`, `platforms`) in `package.json`. Nothing reads `rnpm`: not this repository, and not the Community CLI that RNTester and HelloWorld pin (21.0.0-alpha.1), which reads only `react-native.config.{js,cjs,ts,mjs}`; `community-cli-plugin` takes a platform's package from the `npmPackageName` declared there (`change-management.md`).
- The 0.84 post documents a Hermes V1 opt-out that no longer exists.
- The 0.89.0-rc.2 entry in the root `CHANGELOG.md` says the shared animation backend's flags "remain off by default in stable releases", which the hand-written OSS stable providers on both platforms contradict, on `main` and in `v0.89.0-rc.5` (SKILL.md, Active seams).
- RFC 0759 says core ships a JavaScriptCore integration; 0.81 removed it.
- On when the interop layers go, the sources disagree with each other: `scripts/react_native_pods.rb` says the iOS compile-out switches "will default to 1 in a future React Native release", while the 0.82 post and RFC 0929 keep the layers "for the foreseeable future". Their status is in SKILL.md's Active seams.
- RFC 0607 leaves `document`, `getElementById` and `EventTarget` out of scope, plans `ReadOnly*` global names, says no new consistency mechanism is needed and advises against `instanceof`. The code has `ReactNativeDocument` with `getElementById`, a `ReadOnlyNode` that extends `EventTarget`, globals under the web names that work with `instanceof` (`src/private/setup/setUpDOM.js`) and a per-task revision lock (`LazyShadowTreeRevisionConsistencyManager`).
- `ReactAndroid/src/main/java/com/facebook/react/runtime/README.md` calls bridgeless "not ready for integration for production"; it has been the default since 0.74 and the only mode since 0.82.
- The `RuntimeScheduler` `__docs__` README says that when no task has expired, tasks are selected "by priority, in the order in which they were scheduled"; `TaskPriorityComparer` orders the queue by deadline alone, with no insertion-order tiebreak (`event-loop.md`).
- `RuntimeScheduler_Modern.h` documents `getShouldYield` as callable "from any thread", yet it calls `markYieldingOpportunity`, which writes two plain members with no lock.
- The ResizeObserver `__docs__` README says observations run "against the latest committed tree"; `ResizeObserverManager` reads the revision JS sees, through `ShadowTreeRevisionProvider`.
- `experimental_LayoutConformance`'s docs (`LayoutConformance.js`, copied into `types_DEPRECATED`) say `strict` lays out "in accordance with W3C spec", and `LayoutConformanceProps.h` equates it with `YGErrataNone`, but strict subtrees keep `MinSizeUndefinedInsteadOfAuto` unless `enableFlexboxAutoMinSizeInStrictMode` is on (`layout-text.md`).
- `packages/typescript-config/README.md` says to opt out of the Strict TypeScript API by extending `@react-native/typescript-config/strict`, which `c948b61c051` deleted (the package's `files` list still names the deleted tsconfig); the working opt-out is the README's next paragraph, `react-native-legacy-deep-imports` in `customConditions`.
- `RCTAppDelegate.h` says that defining `RN_ALLOW_MULTIPLE_SCENES` downgrades "the unsupported-configuration crash to a warning", but nothing checks `UIApplicationSupportsMultipleScenes` or reads the macro, so a multi-scene app gets neither (`apple.md`).
- `checkVersions` in `Libraries/Core/ReactNativeVersionCheck.js` says it throws when JS and native are incompatible; it only calls `console.error`, and only in development builds (`change-management.md`).
- `ReactNativeFeatureFlags.config.js` describes two flags that nothing reads: `enableViewRecyclingForImage`, said to recycle `<Image>` views "via ReactViewGroup/ReactViewManager" (only the View, Text and ScrollView managers call `setupViewRecycling()`, and `ReactViewManager` does so only for its own exact class), and `enableDoubleMeasurementFixAndroid`, with which "a subset of components will avoid double measurement on Android" (no code has read it since it was added in `0a5b21c44c8`).
- The KDoc of `ReactNativeNewArchitectureFeatureFlagsDefaults.kt` says the class also modifies static fields in `ReactFeatureFlags`; it only overrides two flag getters.
- The root `gradle.properties` and root `scripts/releases/utils/hermes-utils.js` describe `react.internal.useHermesNightly` as nightly Hermes ("should NOT be turned on for CI or release builds"; "main uses nightly Hermes"). The property substitutes the `hermes-compiler` version that the preinstall hook installs from `latest-v1`, labeled "Hermes V1 prebuilt" (root `build.gradle.kts`), and CI's dry-run and nightly Android builds set it (`build.md`).
