# Testing: tiers, Fantom and CI

This reference covers how React Native is tested: the tiers and what each proves, Fantom (its architecture, what it runs for real and what it stubs, its scheduling contract, observation APIs, pragmas and limits), Jest and the app preset, C++ tests, platform unit tests, RNTester's E2E and visual tests, CI and its snapshot checks, and benchmarks. Paths are relative to the repository root, except those that start with `Libraries/`, `src/`, `ReactCommon/`, `ReactCxxPlatform/`, `ReactAndroid/` or `React/`, which are under `packages/react-native/`; `renderer/` abbreviates `packages/react-native/ReactCommon/react/renderer/` and `fantom/` abbreviates `private/react-native-fantom/`. Neighbors: the C++ host Fantom runs on is `runtime.md`; the event loop it drives, `event-loop.md`; `StubViewTree` and the differ, `mounting.md`; Skia text measurement against platform text, `layout-text.md`; the flag system and release levels, how PRs land and when Meta imports them, `change-management.md`; snapshot policy and stability naming, `public-api.md`; the CMake and Hermes builds the tester reuses, `build.md`.

React Native is tested on a ladder of tiers that trade fidelity for speed. The central idea: **test code in the environment it runs in, and own the queue and the timers so that environment is deterministic.** For JavaScript that runs in apps, that means Fantom, which runs it on Hermes against the real renderer and C++ core, rather than Jest with mocks, so that "the environment that runtime code runs in tests is as close as the real environment as possible" (Rubén Norte, review of react/react-native#58661). Fantom is deliberately not a device: one thread, a stub view tree, Android-flavored JavaScript and Skia text, so platform views, threading and platform text are proven by other tiers, or only inside Meta.

## The tiers

| Tier | Runs for real | Stubbed or absent | Catches | In GitHub CI |
|---|---|---|---|---|
| Flow, TypeScript, ESLint, format | Types and lint rules over all JS, generated TypeScript types | Runtime | Type and contract errors | `lint`, `test_js`, `build_js_types`, Format |
| API snapshots | Public JS types, C++ headers, flag accessors, Android classes | Behavior | Unintended public API change | JS, C++ and flags; not Android |
| Jest (`__tests__/*-test.js`) | Module logic on Node (V8) | Renderer, native modules and components (preset mocks), layout; `Platform.OS` is `ios` | Pure logic, Node tooling, iOS-only JS | `test_js` |
| Fantom (`__tests__/*-itest.{js,ts,tsx}`) | Hermes, React's renderer, the bridgeless C++ host and Fabric core, C++ TurboModules, `RuntimeScheduler`, the event pipeline, C++ Animated | Host platform (`StubViewTree`), threads (one), timers and frame clock (virtual), text (Skia), network, unregistered components | How JS, React and C++ integrate: scheduling, layout, mount instructions, web API semantics | `build_fantom_runner`, `run_fantom_tests` |
| C++ gtest (`ReactCommon/**/tests`) | One library; real Hermes and threads where a test creates them | Whatever the test doesn't construct | Invariants, differ properties, parsers, scheduler ordering | `test_react_common_cxx` |
| Android JVM (`ReactAndroid/src/test`) | Kotlin and Java on Robolectric | JNI and C++ (shadows) | View managers, text spans, module logic | Inside `build_android` |
| iOS XCTest (`packages/rn-tester/RNTesterUnitTests`) | Objective-C++ units inside RNTester | — | Conversions, module methods, timers | Not run; `yarn test-ios` locally |
| RNTester builds, Maestro E2E, visual tests | The whole app on an emulator or simulator, Debug and Release | Everything but the scripted flows | Crashes, platform integration, rendered pixels | `test_android`, `test_ios` |
| Template app and HelloWorld | The npm package as an app consumes it | — | Packaging, Gradle plugin, CocoaPods, SwiftPM | `test_android`, `test_ios` |

## Choosing a tier

One written policy decides between Jest and Fantom: the "Fantom or Jest?" section of `fantom/__docs__/README.md`, which `AGENTS.md` links to. Runtime logic, the JavaScript that runs in apps (`Libraries/`, `src/`), gets Fantom tests, including new cases for a module that already has a Jest test. Jest remains for iOS-specific JavaScript, "because Fantom runs as `Platform.OS === 'android'`", and for code that runs in Node: build tools, scripts, Codegen, the Babel and Metro configuration, the CLI and the dev server.

| Change in | Test with |
|---|---|
| JS in `Libraries/`, `src/`, `packages/polyfills` | Fantom; Jest only for `Platform.OS === 'ios'` branches |
| `packages/virtualized-lists` (outside Fantom's roots) | Fantom through `FlatList` and `SectionList` in `Libraries/Lists/__tests__`; its own suites are Jest |
| Node-side packages and scripts | Jest |
| Pure `ReactCommon` C++ | gtest in that library's `tests/` |
| C++ reachable from JS or React (props, state, layout, mounting, observers) | Fantom, plus gtest for the algorithm |
| Differ and flattening | `renderer/mounting/tests` (randomized `ShadowTreeLifeCycleTest`) and `src/private/renderer/mounting/__tests__/Mounting-itest.js` |
| Kotlin and Java | JVM tests in `ReactAndroid/src/test`; OkHttp use also compiles against 3.14.9 (`test_okhttp3`) |
| Objective-C++ | XCTest in `RNTesterUnitTests`, run locally; CI covers it only through RNTester builds, Maestro and visual flows |
| Platform rendering, user flows, crashes, Release-only behavior | An RNTester visual flow, or a Maestro flow in `packages/rn-tester/.maestro` |

`AGENTS.md` asks every test plan for "the exact commands you ran and their results" and to "Say which checks you could not run".

**Design rule:** New test cases for runtime JavaScript go in the module's Fantom test (create one if there is none), even when a Jest file for it exists; never extend the Jest file. Porting the Jest file's existing coverage is welcome but optional.

## Fantom — `fantom/`, `src/private/testing/fantom/`

Fantom "is implemented as a Jest test runner" (`fantom/__docs__/README.md`): Jest discovers files and reports results, but never executes a test file itself. Its roots are `packages/react-native`, `packages/rn-tester`, `packages/polyfills` and Fantom itself; tests elsewhere aren't found.

```
yarn fantom <regex>                 scripts/fantom.sh: builds the tester if missing; FANTOM_FORCE_OSS_BUILD=1 outside Meta
 └─ jest --config fantom/config/jest.config.js     testRunner fantom/runner/index.js, at most 16 workers
     globalSetup: one Metro server for the whole run
     fantom/runner/runner.js, per test file:
       getFantomTestConfigs(docblock) → 1..12 configurations (pragmas × wildcards)
       per configuration:
         entrypoint-template.js → setConstants, JS-only flag overrides, registerTest(() => require(test))
         bundle over HTTP (platform android, dev or minified), then DELETE the graph
         [hermesc → bytecode]                                         Meta only
         spawn fantom_tester --bundlePath --featureFlags <common flags as JSON>
           main.cpp → TesterAppDelegate → ReactHost (ReactCxxPlatform) → load bundle → $$RunTests$$
           stdout, one JSON object per line: console-log | test-result | benchmark-result
       map to Jest results; source map only for failures, JS profiling or inline-snapshot updates
```

Loading the bundle only registers the tests, because React Native's scheduling is restricted until the bundle has loaded through `BufferedRuntimeExecutor` (89a7238acd4); C++ then calls the `$$RunTests$$` global directly, "outside of the runloop" (`TesterAppDelegate::loadScriptAndRunTests`). One process runs every test of a file for one configuration: module state persists between tests, and a crash (an `abort` from `react_native_assert`, a SIGSEGV) fails the whole file through the tester's exit status.

`scripts/fantom.sh` builds the tester only when `fantom/build/tester/fantom_tester` is missing, so after a C++ change run `yarn workspace @react-native/fantom build` before `yarn fantom`, or the tests run the old native code. JavaScript is rebundled on every run, and CI builds the tester fresh (`build_fantom_runner`).

### What is real, and what is stubbed

- **Real:** the tier table's list. React's Fabric renderer comes from `Libraries/Renderer/implementations`, and React's own tests run it against a JavaScript mock of `nativeFabricUIManager`, so Fantom is where the two meet. The host is `ReactCxxPlatform`'s bridgeless `ReactHost` (`runtime.md`), with the C++ TurboModules that `ReactCxxTurboModuleProvider` and `DefaultTurboModules` register. No Kotlin or Objective-C runs.
- **One thread.** "All methods are expected to be called on the JS thread (Fantom is single-threaded), so no locking is required" (`fantom/tester/src/FantomTimerRegistry.h`). `StubQueue` is the JS message queue: `runOnQueue` only enqueues, under a lock and from any thread, and `flush()` drains on the caller's thread. UI-thread work (`Fantom.runOnUIThread`) runs inline, then `flushEventQueue` fires the event beat (`RunLoopObserverManager::onRender`). Mounting is a pull: `SchedulerDelegateImpl::schedulerShouldRenderTransactions` pulls the transaction and `TesterMountingManager::executeMount` applies it to a `StubViewTree`, on the same thread. Races, thread hops and Android's push model are invisible, except for threads that native code under test starts itself: work such a thread schedules enters the queue whenever the thread gets there, the next work loop to drain the queue runs it, and if any is still queued when the test ends, the root `afterEach` (`validateEmptyMessageQueue`, below) fails the test. Drive such a producer from the test, or stop it and run the work loop before the test ends.
- **Host platform.** The bundle is built for `android`: `Platform.OS` is `'android'` and `.android.js` files load, but no Android code runs. `fantom/tester/src/stubs/StubComponentRegistryFactory.h` registers View, the Text family, Image, ScrollView, Modal, `LayoutConformance` and Fantom's own TextInput descriptors; any other component falls back to the legacy interop descriptor (`ComponentDescriptorRegistry::at`, behind `useFabricInterop`), a View node with `ViewProps`, so its own C++ props, state and measurement go untested. Text and inputs are measured with Skia and bundled fonts, not platform text layout (`fantom/__docs__/rendering.md`). The HTTP and WebSocket clients never answer; image loads answer what `NativeFantom.setImageResponse` scripted.
- **Time.** The animation frame clock (`StubClock`) moves only in `Fantom.unstable_produceFramesForDuration`, in 16.333 ms steps. Timers run on `FantomTimerRegistry`'s virtual clock. Without `Fantom.installTimerMock()`, a zero-delay `setTimeout` fires on the next work loop and delayed or recurring timers never fire; with it, every timer, zero-delay ones included, waits for the mock's `advanceTimersByTime` or `runAllTimers`, which then run the work loop. `HighResTimeStamp`, behind `performance.now()` and the scheduler's clock, reads the real steady clock unless `Fantom.installHighResTimeStampMock()` pins it, which works only in debug native builds (`NativeFantom::forceHighResTimeStamp`).
- **Feature flags.** The tester's `ReactNativeFeatureFlagsDynamicProvider` starts from each flag's `defaultValue`, forces `enableBridgelessArchitecture` and `cxxNativeAnimatedEnabled` on (`fantom/tester/src/main.cpp#setUpFeatureFlags`) and applies the file's `@fantom_flags`. It applies no release level, so where a release level turns a flag on for apps, Fantom tests the other path unless the test sets the flag: C++ Animated, for one, commits props through the legacy path (`UIManager::updateShadowTree`) unless a test sets `useSharedAnimatedBackend` (status: SKILL.md, Active seams).
- **Assertions are live.** The OSS tester is a CMake Debug build (`fantom/build.gradle.kts#configureFantomTester`), so `REACT_NATIVE_DEBUG` is defined and every `react_native_assert` aborts the tester; release apps compile them out.

What Fantom proves is the shared core and its contract with JavaScript. Platform views, platform text, iOS-only JavaScript, races, unregistered components, optimized native code and the flag values apps ship are proven elsewhere: RNTester, devices, Jest for iOS branches, gtests with real threads (`android.md`, `apple.md`).

### The scheduling contract

`Fantom.runTask(fn)` is `scheduleTask(fn)` at `ImmediatePriority` plus `runWorkLoop()`, which drains the message queue (the task, its microtasks, "update the rendering" and the mount; `event-loop.md`) and runs one animation UI tick. Misuse fails instead of passing silently:

- `root.render` outside a task throws, because a benchmark that rendered outside `runTask` "wasn't really doing the rendering, only scheduling a microtask that was never executed" (c925872e72d).
- `runTask` or `runWorkLoop` inside a task throws; nested work goes through `scheduleTask`.
- A root-level `afterEach` calls `NativeFantom.validateEmptyMessageQueue`, so a test that leaves tasks pending fails.
- The first error thrown in a task or microtask is re-thrown from `runWorkLoop`, so a failing assertion inside a task fails the test.
- In dev mode the work loop throws while LogBox is installed, because LogBox intercepts errors: import `@react-native/fantom/src/setUpDefaultReactNativeEnvironment`, never `InitializeCore`.
- Constructing a `WeakRef` or calling `deref` outside the work loop throws: "WeakRefs semantics are tied to the task + microtasks lifecycle" (`fantom/runtime/patchWeakRef.js`).

Native input goes through `enqueueNativeEvent`, `enqueueScrollEvent` or `enqueueModalSizeUpdate` inside `runOnUIThread`, followed by `runWorkLoop`; `dispatchNativeEvent` and `scrollTo` do both. Test bodies are plain synchronous calls: `fantom/runtime/setup.js#runSpec` ignores a returned promise, so an `async` body passes or fails on what runs before its first `await`, and nothing warns. Fantom implements a subset of Jest's API: the `jest` global has only `fn` (no module mocking), and `test.each` and error snapshot matchers are missing.

**Design rule:** Drive every React update and native event through the work loop, and assert after it returns, unless the gap between enqueue and processing is what the test is about. Write test bodies as synchronous functions. Destroy the roots you create: a root lives until `destroy()` or the end of the file's process and keeps its global `Dimensions` while it lives, and nothing checks for leaks (`Root.destroy` still says "TODO: check for leaks"). A test of a native write that React's commits must not lose should put the target where React's commit doesn't clone it, such as inside a memoized subtree: cloning a node with placeholder props re-applies its family's native props (`ShadowNode::clone`), so a direct child of the node React re-renders can pass even when the write was lost.

### Observing results

- `root.getRenderedOutput({props, includeLayoutMetrics, includeRoot}).toJSX()` renders the mounted `StubViewTree`: host views after view flattening (hence the many `collapsable={false}` in Fantom tests), with props from C++ `getDebugProps()`, which omits values equal to their defaults. A prop that `getDebugProps` doesn't list is invisible: Codegen generates the method only for core components (`FBReactNativeSpec`, in `packages/react-native/scripts/codegen/generate-specs-cli-executor.js`), and hand-written lists lag (`AccessibilityProps::getDebugProps` omits `role`).
- `root.takeMountingManagerLogs()` returns the mutation script keyed by `nativeID` (`Insert {type: "View", parentNativeID: "A", index: 0, nativeID: "B"}`), commands dispatched to views included.
- Element APIs (`getBoundingClientRect`, `measure`, DOM traversal) read the real shadow tree; `unstable_getDirectManipulationProps` and `unstable_getFabricUpdateProps` expose what C++ Animated applied synchronously; `createShadowNodeReferenceCounter`, `createShadowNodeRevisionGetter` and `takeJSMemoryHeapSnapshot` find leaks and extra clones.
- `root.takeScreenshot()` paints the mounted revision with CPU Skia; `toMatchSnapshot()` stores a SHA-256 of the pixels, with raster settings pinned so Linux and macOS share baselines (`fantom/__docs__/rendering.md`).

The README's conventions: test through the public `react-native` API and observe through public surfaces; reach into internals only where Fantom lacks a capability, with "a short comment explaining why"; prefer inline `toEqual` on `toJSX()` with a props filter over `toMatchSnapshot`; no trivial assertions, and "When a test fails, understand what should render rather than weakening the assertion to make it pass."

**Design rule:** Make a new C++ prop observable by adding it to `getDebugProps`, not by reading internals from the test, and assert only the props that prove the behavior. Add a capability Fantom lacks, an observation or a control, as a method on the `NativeFantom` spec (`src/private/testing/fantom/specs/NativeFantom.js`, Codegen'd like any module), implemented in `fantom/tester/src/NativeFantom.cpp` and exposed from `@react-native/fantom`.

### Configuration

Docblock pragmas (`fantom/runner/getFantomTestConfigs.js`): `@fantom_flags name:value` for common and JS-only flags, with `name:*` to run both values of a boolean flag; `@fantom_mode dev|opt|*`, or the granular `@fantom_native_opt`, `@fantom_js_opt` and `@fantom_js_bytecode` (exclusive with the mode); `@fantom_disable_coverage`; Meta-only `@fantom_hermes_variant` and `@fantom_react_fb_flags`. Unknown pragmas, values or flags, wildcards on non-boolean flags, more than 12 combinations and unknown `FANTOM_*` environment variables all throw. Each configuration is reported as a suffix on the test name.

Tests run in dev mode: "Do not add `@fantom_mode opt` or `@fantom_mode *` just for extra coverage" (README). In OSS, configurations with optimized native code, Hermes bytecode or Static Hermes are reported as pending ("Optimized mode is not yet supported in OSS"), so GitHub CI runs Hermes on debug native code with source bundles, dev or minified. No configuration names a transform profile, so every bundle is Metro's `default`-profile output, which lowers the classes that release bundles keep (`build.md`, "The Metro integration contract").

**Design rule:** When both values of a flag ship, test the behavior it gates under both with `@fantom_flags name:*` until the flag is removed, branching on `ReactNativeFeatureFlags.name()` for value-specific cases (`Mounting-itest.js` runs `enableFabricCommitBranching:*` and `skipUnchangedChildrenInDifferentiator:*`; the README's FAQ shows the pattern). Pin one value only to switch on a feature the test needs, as `enableIntersectionObserverByDefault:true` installs the `IntersectionObserver` global; the other path then goes untested in Fantom, so say so where it matters.

## Jest — `jest.config.js`, `jest/preprocessor.js`, `packages/jest-preset`

The repository's config transforms with `jest/preprocessor.js` (React Native's Babel transformer plus inline requires), resolves `ios` platform files (`haste.defaultPlatform`), enables modern fake timers globally, and loads `packages/jest-preset/jest/local-setup.js`: the preset's `setup.js`, plus `console.error` and `console.warn` turned into throws, in this repository only. The preset mocks native modules from a fixed list (`packages/jest-preset/jest/mocks/NativeModules.js`), renders host components as plain elements through react-test-renderer, defines `nativeFabricUIManager` as `{}` and maps `requestAnimationFrame` to `setTimeout`. So Jest runs no layout, Fabric, TurboModules, native events or Hermes, and what that hides is concrete: porting `TextInput`'s Jest test found a focus test that "only passed by monkey-patching `currentProps`" (f69a56696bb).

The transform has no `babel-plugin-jest-hoist`, so `jest.mock` runs where it is written: put it above the `require`s it must affect rather than relying on inline requires to defer them. A mock that runs too late doesn't fail: the test silently runs the real module, side effects included.

`@react-native/jest-preset` is the preset apps use. **Design rule:** When you add public API to a module the preset mocks, update its mock (`packages/jest-preset/jest/mocks/`) in the same change, or apps' tests see `undefined`. The host mocks don't follow it for refs: `packages/jest-preset/jest/mockNativeComponent.js` and the `MockNativeMethods.js` beside it, which the `View`, `Text`, `TextInput` and `ScrollView` mocks install on their instances, define only `measure*`, `setNativeProps`, `focus` and `blur`, so a ref in apps' Jest tests has no DOM node member and no `getTextLayout()`.

## C++ tests — `ReactCommon/**/tests`

GoogleTest files sit beside each library and are written for Meta's Buck build: "Test headers are included by the paths Buck exports them under". In OSS, `fantom/tester/react-common-tests/CMakeLists.txt` builds one executable per `tests/` directory (and `ReactCommon/yoga/test`) against the libraries `fantom_tester` links, registers every case with `gtest_discover_tests` so each runs in its own process ("some suites leave global state behind"), compiles with `-Wno-error`, skips `benchmarks/`, and excludes three Hermes debugger cases by name. `./gradlew :private:react-native-fantom:testReactCommon` builds and runs them, with clang 18 in CI. The glob covers `ReactCommon` only: `ReactCxxPlatform`'s tests aren't built in OSS.

The utilities define the house style: `ReactCommon/react/test_utils` (`Entropy`, `shadowTreeGeneration.h`, `MockClock`), `renderer/element` (`ComponentBuilder`, `Element`) for declarative shadow trees, `renderer/mounting/stubs` (`StubViewTree`, `buildStubViewTreeWithoutUsingDifferentiator`), and `renderer/runtimescheduler/tests` (`StubQueue` and `StubClock` over a real Hermes runtime, with real threads for synchronous access). `ShadowTreeLifeCycleTest` is randomized differential testing: it mutates random trees, applies the differ's mutations to a `StubViewTree`, compares the result with a tree built without the differ, and logs the `Entropy` seed for replay. C++ feature flags are overridden with a `ReactNativeFeatureFlagsDefaults` subclass and `dangerouslyReset` between tests.

## Platform unit tests

- **Android:** JVM tests under `ReactAndroid/src/test` on Robolectric (`sdk=33`, above React Native's `minSdk` of 24), Mockito and AssertJ, with shadows for `SoLoader`, native maps and arrays, `FabricUIManagerBinding` and others, so no JNI or C++ runs. `ReactNativeFeatureFlagsForTests.setUp()` serves the Kotlin defaults without JNI. They run in `build_android` (Gradle `build` with `-PenableWarningsAsErrors=true`) and again against OkHttp 3.14.9 in `test_okhttp3`. `FabricMountingManagerInstrumentationTest.kt` is excluded from Gradle: it needs "native test libraries not available in the OSS Gradle build (Buck-only)".
- **iOS:** `RNTesterUnitTests` (XCTest; `yarn test-ios` runs `scripts/objc-test.sh test`, which starts Metro) and the CocoaPods Ruby tests run in CI only when `.github/actions/test-ios-rntester` gets `run-unit-tests: true`, which no workflow passes. The target still gains tests (`RCTTimingClockChangeTests.mm`), but since nothing builds it in CI it can stop compiling unnoticed: run `yarn test-ios` for changes it covers. `React/Tests` (Fabric component view tests) is excluded by `packages/react-native`'s `React-Core.podspec` and `Package.swift` and absent from the RNTester project, so only Meta's build can run it.

## RNTester, E2E and visual tests

RNTester (`packages/rn-tester`) is the showcase of every component and API, the surface for manual verification, and the app CI builds and drives. Its builds are the native smoke test: `native_builds_gate` requires `build_android` and the iOS `test_rntester` Debug and Release builds (SwiftPM), except for a platform the path filters skip, and CI also builds it once with CocoaPods.

- **Maestro E2E:** `packages/rn-tester/.maestro/*.yml`, black-box flows on an API 35 emulator (running the arm64 APK under translation) and an iOS simulator, Debug and Release. Timing-sensitive flows are tagged `release-only` and skipped on Debug.
- **Visual regression:** flows in `packages/rn-tester/visual-tests/flows` capture screenshots cropped to a `testID` on one canonical device per platform. Visual Compare RNTester, a trusted `workflow_run` workflow, compares them with the baseline captured for the PR's base commit and device environment, strictly by default (`packages/rn-tester/visual-tests/config.json` loosens three rotation tests). Baselines live in a public bucket, never in the repository. The per-platform checks are neutral on differences; an approval check fails until a maintainer applies `visual-change-approved`, which is removed if a later push changes the differences. **Design rule:** Keep an example's content fixed, and make it deterministic rather than adding a tolerance in `config.json`.

## CI: what runs, what blocks, what to regenerate

`.github/workflows/test-all.yml` runs on pull requests and on pushes to `main` and `*-stable`. `check_code_changes` computes path filters: `any_code_change`; `should_test_android` and `should_test_ios`, false for a change isolated to the other platform; `should_test_fantom`, which also skips platform-only and docs-only PRs. `lint` (shellcheck, markdownlint, report-only ESLint, Flow, legacy TypeScript) gates `test_js` (`scripts/run-ci-javascript-tests.js`: the flag-accessor and type-snapshot checks, ESLint, Flow, the Codegen builds and Jest, on Node 24 and 22.13.0), `build_js_types`, `build_fantom_runner` and `test_react_common_cxx`. `test_android` and `test_ios` build RNTester, the npm package, the template app and HelloWorld, and run E2E and visual capture. Other workflows validate C++ API snapshots, check formatting, comment on `ReactNativeApi.d.ts` changes and compare visual captures.

Flakiness is absorbed by retries with the oracle unchanged: `.github/actions/run-fantom-tests` reruns the whole `yarn fantom --ci` suite up to three times in a job, and Test All runs that job up to three times, only the last with `fail-on-error: true`, so Fantom fails Test All only when all nine attempts fail; E2E retries jobs on Android and flows on iOS. Snapshot baselines stay read-only on every attempt. Where nondeterminism is inherent, the loosening is scoped and stated: `release-only` flows, flows guarded to the platform where they are stable, and the rotation visual tests' tolerance.

Which checks block a merge is GitHub configuration, not code. `native_builds_gate` is written to be the required native-build check: "Unlike the builds, it reports a result even when a platform is intentionally skipped" (`test-all.yml`). On 2026-12-04, GitHub's rules API listed one required status check for `main`, "Meta Internal-Only Changes Check". How PRs land, and when Meta imports one for internal testing, is `change-management.md`.

| Generated artifact | Regenerate | Checked by |
|---|---|---|
| `packages/react-native/ReactNativeApi.d.ts` (strips `unstable_` and `experimental_`) | `yarn build-types` | `test_js` (`--validate`); Analyze API Changes comment |
| `scripts/cxx-api/api-snapshots/*.api` | `yarn cxx-api-build` (Doxygen) | Validate C++ API Snapshots (native paths only; `public-api.md`) |
| `ReactAndroid/api/ReactAndroid.api` | `yarn android-api-build` | Not GitHub CI; Buck-only entries are added on import |
| Feature flag accessors (JS, Kotlin, C++) | `yarn featureflags` | `test_js` (`--verify-unchanged`) |
| Jest `.snap` | `yarn test <path> -u` | `test_js` (`--ci` never writes) |
| Fantom `.snap` and screenshot PNGs | `yarn fantom <path> -u` | Fantom CI (`--ci`) |
| RNTester visual baselines | Published from `main` after merge | Visual Compare, approval label |

**Design rule:** Regenerate every snapshot a change touches in the same change, and never hand-edit generated output (`AGENTS.md`).

## Benchmarks

`Fantom.unstable_benchmark.suite(name, options)`, with `.test`, `.test.each` and `.verify`, wraps tinybench (`fantom/src/Benchmark.js`). A `-benchmark-itest` file, or one that calls `unstable_benchmark.suite(`, defaults to `opt` mode. The clock, `NativeCPUTime.getCPUTimeNanos()` (`ReactCommon/react/nativemodule/cputime/CPUTime.h`), is monotonic wall time on macOS (`mach_absolute_time`) and reported inaccurate on Linux, where measuring throws; its per-thread CPU clock needs `USE_POSIX_TIME`, which no file in the repository defines.

A suite runs in test mode by default, one iteration with no warmup, so a broken benchmark fails like a test; `yarn fantom --benchmarks` measures, in band. CI never passes `--benchmarks`, so it only checks that suites run, and since benchmark files default to `opt`, OSS reports most of them as pending: only suites that opt out of native optimization and bytecode run on GitHub at all. A suite in a dev build throws, even in test mode, unless it sets `disableOptimizedBuildCheck`, and a focused `.only` task fails "to prevent it from being committed". With `--benchmarks`, `@fantom_flags name:*` prints a p50 ranking across the configurations, the in-repo A/B harness. C++ microbenchmarks (`ReactCommon/**/tests/benchmarks`, Google Benchmark) aren't built in OSS, and device performance is measured outside CI, in PR test plans.

**Design rule:** Back a performance claim with a measurement in an optimized build of the path it changes; a benchmark in test mode only proves the benchmark still runs. OSS Fantom measures only on macOS, on debug native code and `default`-profile JavaScript (Configuration), so measure a hot path in a release build on a device. The exception is a path that exists only in development builds: the `console.createTask` benchmarks force `@fantom_mode dev` "because Fusebox infra is not installed in production builds". A suite that forces dev mode only so that it runs in OSS measures development-build costs, and its numbers should say so.

## What only Meta's builds run

Fantom tests "also run as part of the PR import process" (README), with Static Hermes as Meta's default variant (`DEFAULT_HERMES_VARIANT`) and the optimized, bytecode and Static Hermes configurations that OSS reports as pending. Meta-internal suites (`-test.fb.js`, `-itest.fb.js`) run only there, and the native tests every OSS build file excludes can run only in Meta's Buck build: `React/Tests`, `ReactCxxPlatform`'s tests, Android instrumentation tests and C++ microbenchmarks. Sanitizers, C++ debugging and C++ profiling in Fantom work only on Meta's Buck tester path (`fantom/runner/utils.js#getBuckModesForPlatform`, `fantom/runner/executables/tester.js`). **Design rule:** When a change's risk lies in code only Meta's build exercises, say so in the test plan rather than citing a green GitHub run.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Jest tests of runtime JavaScript | legacy | none; the "Fantom or Jest?" policy sends new cases to Fantom, and suites are being ported |
| Fantom optimized native, bytecode and Static Hermes configurations | gated | reported pending in OSS (`FANTOM_FORCE_OSS_BUILD`, which `scripts/fantom.sh` sets outside Meta's tree); run at Meta |
| Fantom sanitizers, C++ debugging and C++ profiling | gated | `FANTOM_ENABLE_ASAN`, `FANTOM_ENABLE_TSAN`, `FANTOM_DEBUG_CPP`, `FANTOM_PROFILE_CPP`: Meta's Buck tester path only |
| Fantom benchmark API | experimental | `Fantom.unstable_benchmark`; measures only under `yarn fantom --benchmarks`, which CI never passes |
| Fantom REPL | experimental | `yarn fantom-cli` |
| ReactCommon gtests in GitHub CI | default | `test_react_common_cxx` on any code change |
| `ReactCxxPlatform` gtests, C++ microbenchmarks, `React/Tests`, Android instrumentation tests | gated | excluded from every OSS build file; only Meta's Buck build can run them |
| `RNTesterUnitTests` and the CocoaPods Ruby tests in CI | gated | `run-unit-tests` input of `test-ios-rntester`: `false`, and no workflow sets it |
| RNTester visual regression | default | Visual Compare RNTester; platform checks neutral on differences, the approval check failing until `visual-change-approved` |
| Android API snapshot check (`yarn android-api-validate`) | gated | by hand only: no CI job runs it, and the validator plugin's own check is off (`binaryCompatibilityValidator.validationDisabled=true`) |
| `public-api-test` Jest snapshot | removed | replaced by `ReactNativeApi.d.ts` |
| iOS integration tests (`RCTTestRunner`, `IntegrationTests`) | removed | deleted because every test needed the bridge |
| Appium and WebDriverIO E2E (`rn-tester-e2e`, RFC 0684), Maestro Cloud | removed | replaced by Maestro on CI emulators and simulators |

## Direction

- **Fantom replaces Jest for runtime JavaScript**: the written policy, the bulk port of runtime Jest suites in June 2026, reviewers redirecting community PRs, and the README: "We are considering fully deprecating 'vanilla' Jest in favor of Fantom for all JavaScript tests". The README's opening "This is experimental!" is stale against its own FAQ ("here to stay") and the review practice. Write new runtime tests in Fantom through the public API.
- **Fantom gains fidelity where it was mocked**: deterministic virtual timers, Skia text measurement and screenshots, TypeScript test files, renderer suites passing on public React. Build a missing capability into Fantom (`NativeFantom` and the tester), not into Jest mocks.
- **Meta-only coverage moves into public CI**: ReactCommon gtests, added because "a change that breaks one passes every GitHub check and fails only after import" (6990b944ea6); `.fb` Fantom suites exported once they pass on public React; visual tests to absorb Meta's internal jest-e2e rendering coverage, with a plan to "make the checks required once they've proven reliable" (b1755a38e99); scripts for the Android API snapshot. iOS unit tests went the other way. Add coverage to a public tier, and name what only Meta runs in the test plan.
- **CI runs only what a change can affect**: path filters skip Fantom and the other platform's jobs, and `native_builds_gate` turns an intentional skip into a passing result. Gate a new job on the `check_code_changes` filters, and route a job that should block merges through a gate that reports a result when it is skipped.
