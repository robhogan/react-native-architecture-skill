# Build and distribution

This reference covers how React Native reaches an app's build: the npm and Maven artifacts and how they are resolved, how Gradle, CocoaPods and SwiftPM consume them, the contract between prebuilt and source builds, the build descriptions of one source tree (CMake, prefab, podspecs, `Package.swift`), the settings React Native owns for every app, Hermes distribution and versioning, third-party native dependencies, the Gradle plugin and autolinking, the Metro and Babel defaults, release publication, and the toolchain floors. Paths are relative to `packages/react-native/`; `renderer/` abbreviates `ReactCommon/react/renderer/` and `ReactAndroid/…/` abbreviates `ReactAndroid/src/main/java/com/facebook/react/`. Paths starting with `private/`, `packages/`, `.github/` or `scripts/releases`, and `scripts/try-set-hermes-compiler-prebuilt.js`, `AGENTS.md` and the root `Gemfile`, `gradle.properties` and `build.gradle.kts`, are relative to the repository root. Neighbors: `codegen.md` (how builds run codegen), `public-api.md` (C++ API tiers, `RN_STRICT_API`, snapshots, what counts as breaking), `runtime.md` (JSI evolution, Hermes integration), `android.md` and `apple.md` (app integration, `SoLoader`, Kotlin API compatibility, iOS legacy removal), `testing.md` (CI lanes), `change-management.md` (flags, skew, legacy removal).

Three contracts explain most of this area: a prebuilt binary is an optimization of the source build, never a different product; React Native, not the app or a library, owns every setting that decides binary compatibility, because the prebuilt and the code compiled against it must agree; and one source tree is described to several build systems, mostly by hand, so the recurring regression is one description drifting from the others.

## What ships where

| Artifact | Coordinates | Version | Built by |
|---|---|---|---|
| JS, every native source, podspecs, CMake utilities, CocoaPods and SwiftPM scripts | npm `react-native` (`package.json#files`, without `Package.swift`) | React Native (`1000.0.0` on main) | — |
| Gradle plugin, as source the app's build compiles | npm `@react-native/gradle-plugin`, through `includeBuild` | React Native's | — |
| The `spm` command; codegen | npm `@react-native/community-cli-plugin`, `@react-native/codegen` | React Native's | — |
| Android AAR: classes, `libreactnative.so`, `libjsi.so`, `libhermestooling.so`, prefab headers | Maven `com.facebook.react:react-android` | React Native | `ReactAndroid` (Gradle, CMake) |
| iOS tarballs per flavor (Debug, Release): core (`React.xcframework` plus headers-only `ReactNativeHeaders.xcframework`, also published alone for SwiftPM), third-party dependencies (`ReactNativeDependencies` plus a headers sidecar), dSYMs | Maven `com.facebook.react:react-native-artifacts`, by classifier (`ReactAndroid/external-artifacts/build.gradle.kts`) | React Native | core: `Package.swift` through `scripts/ios-prebuild`; dependencies: `scripts/releases/ios-prebuild` |
| Hermes VM | Maven `com.facebook.hermes:hermes-android`, `com.facebook.hermes:hermes-ios` | Hermes | the Hermes repository |
| `hermesc` | npm `hermes-compiler` | Hermes | the Hermes repository |

- **Resolution.** Every resolver tries React Native's mirror, `https://repo.reactnative.dev/maven2`, before Maven Central; nightlies are `-SNAPSHOT`s on Sonatype's snapshot repository; `ENTERPRISE_REPOSITORY` (iOS, release artifacts only) or `exclusiveEnterpriseRepository` (Gradle, where RNGP then adds no public repository) replaces the public repositories; and `1000.0.0` is never requested, though the SwiftPM tooling resolves it to the latest nightly. Five implementations in three languages: `DependencyUtils.configureRepositories` (Kotlin); `ReactNativePodsUtils.maven_repository_urls` (`scripts/cocoapods/utils.rb`) and `maven_repository_urls` (`sdks/hermes-engine/hermes-utils.rb`); `scripts/ios-prebuild/utils.js` and `scripts/spm/download-spm-artifacts.js`.
- **Cache.** CocoaPods and SwiftPM share iOS downloads in `~/Library/Caches/ReactNative/` (`RCT_SKIP_CACHES=1` bypasses it). CocoaPods checks a tarball against Maven's `.sha1` when one is published and skips the check otherwise; SwiftPM checks nothing.

**Design rule:** Change an artifact's name, layout or resolution in its producer, every consumer and all five resolvers in one commit, and keep artifacts already published installable: version overrides and SwiftPM's nightly resolution fetch versions other than the one npm pins.

## How an app consumes React Native

### Android

- **Forced versions.** An app applies `com.facebook.react.settings` (autolinking, below) and `com.facebook.react` (`ReactPlugin`). The plugin reads `VERSION_NAME` from `ReactAndroid/gradle.properties` and `HERMES_VERSION_NAME` from `sdks/hermes-engine/version.properties` (`DependencyUtils.readVersionAndGroupStrings`), then in every project of the build forces `react-android` and `hermes-android` to those versions and substitutes the voided and moved coordinates (`configureDependencies`).
- **No engine in the AAR.** `ReactAndroid` excludes `libhermesvm.so` and takes `hermes-engine` as `compileOnly`, leaving the engine to the consumer; RNGP drops the unused engine's libraries per variant (`NdkConfiguratorUtils.configureJsEnginePackagingOptions`).
- **App C++.** `libappmodules.so` builds against prefab: `ReactAndroid/cmake-utils/ReactNative-application.cmake` calls `find_package(ReactAndroid)` and links `jsi`, `reactnative` and the autolinked libraries. RNGP supplies `ReactAndroid/cmake-utils/default-app-setup/CMakeLists.txt` when the app names no CMake file, and its `OnLoad.cpp` compiles when the app has no `.cpp` of its own. Codegen targets, the app's and each autolinked library's, reuse one precompiled header owned by `reactnative_pch` (`ReactAndroid/cmake-utils/ReactNative-precompiled-header.cmake`), so the owner and every consumer must share the flags that shape it (`-Xclang -fno-pch-timestamp`, C++20 without extensions), or clang rejects it.
- **From source.** Only through `includeBuild('../node_modules/react-native')` and dependency substitution onto `:packages:react-native:ReactAndroid` and its `hermes-engine` (`settings.gradle.kts`), which the website offers to "end-to-end test a fix", not to ship.

### iOS through CocoaPods

- **Pods.** `use_react_native!` (`scripts/react_native_pods.rb`) declares every React Native pod as a local `:path` pod, mostly one podspec per source directory, and runs codegen during `pod install` unless `RCT_SKIP_CODEGEN=1` or `RCT_IGNORE_PODS_DEPRECATION=1` (`codegen.md`).
- **Prebuilt when available.** `ReactNativeCoreUtils.setup_rncore` and its dependencies twin use a prebuilt only when its artifact exists for this version, and otherwise log "reverting to building from source". `1000.0.0` has none, so a local RNTester `pod install` on main builds core from source with the same Podfile.
- **Prebuilt mode.** `React-Core-prebuilt` vends `React.xcframework` and flattens `ReactNativeHeaders` into its `Headers/`. Core podspecs list sources through `podspec_sources(sources, headers)`, which returns only the headers in this mode. The pods in `RNCoreFacades::FACADE_PODS` (`React-Core`, `Yoga`, …) install as dependency-only facades, since their source podspecs ship headers that shadow the framework's (`scripts/cocoapods/rncore_facades.rb`), and the third-party pods become facades over `ReactNativeDependencies`, so a community podspec's `s.dependency "RCT-Folly"` resolves locally instead of compiling trunk sources beside the binary (`scripts/cocoapods/__docs__/prebuilt-deps.md`).
- **Flavors.** A script phase swaps in the Debug or Release tarball (`scripts/replace-rncore-version.js` and its Hermes and dependency twins), choosing Debug when `GCC_PREPROCESSOR_DEFINITIONS` contains `DEBUG=1`, so a custom configuration gets the flavor its defines select.
- **The core prebuild** has `ios`, `ios-simulator` and `mac-catalyst` slices only (`.github/workflows/prebuild-ios-core.yml`). It compiles `Package.swift`, whose `Target.reactNativeTarget` defines `USE_HERMES`, `RCT_REMOVE_LEGACY_ARCH`, `HERMES_V1_ENABLED` and `RN_BUILDING` in every target, and it includes core's own codegen output (`FBReactNativeSpec`, generated by `scripts/ios-prebuild/setup.js`), so changing a core spec changes the binary.

### iOS through SwiftPM

`npx react-native spm` (status: SKILL.md, Active seams) injects local package references into the app's existing `.xcodeproj` (`scripts/spm/__docs__/README.md`), reversibly (`.spm-injected.json`), and consumes only the prebuilt artifacts; `pod install` on a converted app stops (`ReactNativePodsUtils.error_if_spm_injected`). "Headers go through SwiftPM; runtime binaries do not": a `binaryTarget` "cannot vary by build configuration", so generated Xcode build settings link the flavored binaries, chosen by configuration name (Debug when it contains `debug` or `development`), not by CocoaPods' `DEBUG=1` test, and React Native's headers resolve through package products, never `-I` search paths (`scripts/spm/__docs__/spm-header-paths-contract.md`). No SwiftPM path builds React Native from source.

## Prebuilt and source must mean the same thing

For headers the identity holds by construction: "**content authority = the source files, layout authority = the spec.** No header is ever edited", and R3 forbids include rewriting because that "is what keeps source builds and prebuilt builds semantically identical" (`scripts/ios-prebuild/__docs__/headers-rules.md`). The layout derives from the podspecs' globs, and its contracts fail closed: a path collision (R8) or a drifted allowlist stops the compose, `scripts/ios-prebuild/headers-verify.js` compiles consumer-shaped smoke tests, and `React-Core-prebuilt`'s `prepare_command` fails on a tarball without `ReactNativeHeaders.xcframework`. Availability fails open, to a source build. For compiled code the identity holds only as far as two hand-written descriptions agree: the prebuilt compiles `Package.swift`, a CocoaPods source build the podspecs.

A prebuilt freezes every compile-time choice: "An app-level setting cannot reach the prebuilt React Native frameworks, so the fix belongs here" (Christian Falch, `60c817e9256`, moving iOS Release builds to `-O2` to match Android). An option the binary cannot honor has to say so, and not all do: `RCT_REMOVE_LEGACY_MODULE_INTEROP=1` and `RCT_REMOVE_LEGACY_COMPONENT_INTEROP=1` warn that with a prebuilt they only prune the app's headers (`ReactNativePodsUtils.set_legacy_interop_removal_flags`), but `RCT_REMOVE_LEGACY_ARCH=0` and `USE_THIRD_PARTY_JSC=1`, which the prebuilt can't honor ("Precompiled binaries are only supported with hermes", `Package.swift`), neither warn nor switch to a source build.

**Design rule:** Give a new compile-time option the same meaning in source and prebuilt builds, or make `pod install` say that it needs `RCT_USE_PREBUILT_RNCORE=0`. Fix a header, define or flag in the source and the shared descriptions, never only in the packaging step.

## Build units: one tree, many descriptions

React Native's native code lives once (`ReactCommon`, `ReactAndroid/src/main/jni`, `React`, `ReactApple`) and is described to each build system separately. Only the prebuilt header layout and the CocoaPods facades derive from the podspecs; the rest is written by hand and no test compares them, so drift surfaces in whichever lane consumes the stale description, or downstream. No iOS CI job compiles core through its podspecs (CocoaPods jobs install the run's own prebuilt tarballs through `RCT_TESTONLY_RNCORE_TARBALL_PATH` and `RCT_USE_LOCAL_RN_DEP`), so a core podspec's source list is exercised only by local RNTester builds and apps that build core from source (lanes: `testing.md`).

| Build | Description | How sources are found |
|---|---|---|
| Android NDK, Fantom, `ReactCxxPlatform` | a `CMakeLists.txt` per directory: an `OBJECT`, `STATIC` or `INTERFACE` library calling `target_compile_reactnative_options` | `file(GLOB … CONFIGURE_DEPENDS *.cpp)`, mostly non-recursive; platform directories listed |
| Android aggregation | `ReactAndroid/src/main/jni/CMakeLists.txt`: `add_react_common_subdir`, then each library's `$<TARGET_OBJECTS:…>` and includes into `reactnative` | explicit list |
| Android headers for apps and libraries | `preparePrefab` in `ReactAndroid/build.gradle.kts` (modules `jsi`, `reactnative`, `hermestooling`) | explicit directory list |
| Android JNI loading | `ReactAndroid/…/soloader/OpenSourceMergedSoMapping.kt`: `mapLibName`, `invokeJniOnload` and an `external fun` per merged library with a `JNI_OnLoad` | explicit list |
| iOS source build | a podspec per directory (`header_dir` is the include namespace) and its `pod` line in `use_react_native!` | per-pod globs, non-recursive in most podspecs, `**` with `exclude_files` in others such as `React-Fabric` |
| iOS prebuilt core | a target in `Package.swift` ("For each target, we added the equivalent podspec") | the target's directory, or the subdirectories it lists, recursively, minus `excludedPaths` |
| iOS prebuilt headers | `scripts/ios-prebuild/headers-inventory.js` (podspec globs), then rules R1–R12 in `scripts/ios-prebuild/headers-spec.js` | derived, with allowlists |
| Library contract | `install_modules_dependencies` (CocoaPods); `ReactNative-application.cmake` (CMake); SwiftPM: a `Package.swift` per library (`npx react-native spm scaffold` writes one), the products and defines in `spm-header-paths-contract.md`, `package.json`'s `swiftpmConfig` | explicit dependency lists |
| Meta | Buck, outside the repository (tests "not available in the OSS Gradle build (Buck-only)", `ReactAndroid/build.gradle.kts`) | — |

**Design rule:** A new C++ module needs its `CMakeLists.txt` and every aggregator that uses it (`ReactAndroid`, Fantom, `ReactCxxPlatform`); a podspec (sources through `podspec_sources`, `mark_as_react_native_build` last) and its `pod` line; a `Package.swift` target that excludes `tests` and other platforms' `platform/*` directories, since targets are recursive and a stray gtest file breaks every prebuilt slice; prefab entries if a public header reaches it; an `OpenSourceMergedSoMapping` entry if it has a `JNI_OnLoad`; and an `install_modules_dependencies` entry if library code must see it. A new subdirectory of an existing module reaches its `Package.swift` target (exclude its `tests`) but not most CMake or podspec globs: list it in each.

**Design rule:** A podspec whose code ships in `React.xcframework` lists sources through `podspec_sources` and has a `Package.swift` target. Listed directly, its sources compile again beside the prebuilt framework (duplicate classes and symbols at runtime); without a target, its code is missing in prebuilt mode. A pod with no target, such as `React-RCTPushNotification`, lists its sources directly.

### Android: one merged library and two satellites

Most native code compiles into per-directory CMake libraries whose object files link into one `libreactnative.so`, which cut app size by about 3.8 MB and median startup by about 15 ms (0.76 release post). `target_merge_so` (`ReactAndroid/src/main/jni/first-party/jni-lib-merge/SoMerging-utils.cmake`) renames each library's `JNI_OnLoad` to a weak symbol and `OpenSourceMergedSoMapping` replays them, so `SoLoader.loadLibrary("fabricjni")` still reaches the right code. `libhermestooling.so` stays separate because "They need to be isolated as RNGP will remove those libraries based on the library the user decides to pick" (Nicola Corti, `db80d78d7a3`), and `libjsi.so` because Hermes links against it (below). Libraries link `ReactAndroid::reactnative`; `REACTNATIVE_MERGED_SO`, set by `ReactNative-application.cmake`, lets a library's CMake also build against releases before the merge.

**Design rule:** Put engine-agnostic native code in `libreactnative.so`, "the only .so that is loaded from apps/libraries" (`68453a1f90b`), and Hermes-specific code in `hermestooling`. Don't add a shipped `.so`.

### Header visibility

- **iOS.** A `ReactCommon` podspec's `header_dir` mirrors the header's path under `ReactCommon` (or under a `platform/<os>` root), so one `#include <react/…>` spelling resolves in every build. In the prebuilt layout, `<React/…>` comes from `React.framework`, React Native's other namespaces from `ReactNativeHeaders`, and third-party ones from `ReactNativeDependencies` (`DEPS_NAMESPACES`, enforced against the artifact in both directions). An Objective-C header joins the `React` module only if it reaches no C++ and no third-party header outside `#ifdef __cplusplus` (R4). An include alone can break libraries: `TurboModule.h` including the `React/Bridging.h` umbrella led libraries built with their own `-DFOLLY_NO_CONFIG` into `folly/coro` headers the prebuilt doesn't ship (`52efed6437f`).
- **Android.** Prefab ships only the listed directories, so a public header that starts including another directory breaks third-party builds until it is exported: headers began "importing `AnimationChoreographer.h` from `react_renderer_animationbackend` which is not exposed via prefab" (`62d89cb5ac8`).
- **`RN_BUILDING`** keeps the C++ API guards (`public-api.md`) inert, so it must reach React Native's own targets and nothing else: `add_compile_definitions(RN_BUILDING)` after the third-party subdirectories in `ReactAndroid/src/main/jni/CMakeLists.txt` (and Fantom's), `mark_as_react_native_build` "last in the spec block" of a podspec, a define in `Target.reactNativeTarget`.

**Design rule:** Treat a public header's transitive includes as part of the build contract. When one gains an include, check the prefab list, R4 and the flags libraries compile with; `react-native-community/nightly-tests`, which builds popular libraries against each nightly, is the canary.

## Binary compatibility across the prebuilt boundary

- **Layout-affecting defines.** `RN_SERIALIZABLE_STATE` adds members and virtual methods to `Props` on Android (`renderer/core/Props.h`), and `NDEBUG` selects `RN_DEBUG_STRING_CONVERTIBLE` through `REACT_NATIVE_DEBUG` or `REACT_NATIVE_PRODUCTION` (`ReactCommon/react/debug/flags.h`, `renderer/debug/flags.h`). Code compiled with other values than the binary it links breaks the one-definition rule, which crashes at startup (Android, `c059ae1b77b`) or fails the link: under SwiftPM, "Without `NDEBUG` in Release, the `DebugStringConvertible` vtable and the `ShadowNode` layout differ from the prebuilt React framework, and the link fails" (`spm-header-paths-contract.md`). Each build system sets them in one place: on Android, `RN_SERIALIZABLE_STATE` in `target_compile_reactnative_options` (`ReactCommon/cmake-utils/react-native-flags.cmake`) and `NDEBUG` through the variant's CMake build type, which Gradle pairs with the same published `react-android` variant (`debug`, `release`, `debugOptimized`); on CocoaPods, in every pod's Release-type configurations (`add_ndebug_flag_to_pods_in_release`); on SwiftPM, in the generated manifests.
- **Toolchain.** C++20 everywhere: "With this change, RN takes ownership of the version of C++ that must be supported" (`bd50c4a460a`). Android uses the shared C++ runtime (RNGP passes `-DANDROID_STL=c++_shared` and picks one `libc++_shared.so`), and the app templates pin React Native's NDK (`private/helloworld/android/build.gradle`). RNGP depends on AGP and the Kotlin Gradle plugin as `implementation`, so it decides their versions, and aligns every project to JDK 17 (`JdkConfiguratorUtils`). iOS prebuilds set `BUILD_LIBRARY_FOR_DISTRIBUTION=YES` for Swift module stability (`scripts/ios-prebuild/build.js`).
- **One definition of JSI.** On iOS, JSI's implementation lives in `hermesvm.framework`: `React-jsi` and `Package.swift`'s `jsi` target exclude `jsi/jsi.cpp` ("Including them also in react-native will violate the One Definition Rulle" [sic], `ReactCommon/jsi/React-jsi.podspec`). On Android, React Native ships `libjsi.so` and Hermes links against it: a source build of Hermes compiles against `ReactCommon/jsi` with `-DHERMES_BUILD_SHARED_JSI=True` (`ReactAndroid/hermes-engine/build.gradle.kts`), and a prebuilt `libhermesvm.so` resolves JSI's symbols from React Native's `libjsi.so` when it loads.

**Design rule:** React Native owns, for the whole app, every setting that changes layout or ABI. Add one only through each build system's shared helper, never per library or per pod, and keep libraries from overriding it, as `install_modules_dependencies` does by appending `-DFOLLY_CFG_NO_COROUTINES=1` after a library's own flags. The helpers' reach differs: `react_native_post_install` touches every pod, but a library's own Android CMake must call `target_compile_reactnative_options` itself, as codegen's generated CMake does (required of custom CMake since the 0.81 release post).

## Hermes: versioned apart, ABI-coupled through JSI

- **Released from the Hermes repository.** Hermes V1 is built, published and tagged by the Hermes repository's "RN Build Hermes" workflow (Maven `com.facebook.hermes:*`, npm `hermes-compiler`, a `hermes-v<H>` tag) on its own version line, from an `<H>-stable` branch whose picks come from `static_h`; only Meta's release crew publishes it (reactwg `guide-hermes-release.md`). React Native consumes it by version.
- **Main floats, branches pin.** On main, `package.json` declares `"hermes-compiler": "0.0.0"` and the repository's `preinstall` hook (`scripts/try-set-hermes-compiler-prebuilt.js`) installs `hermes-compiler@latest-v1`; CI off stable branches resolves the same tag, and `react.internal.useHermesNightly` in the root `gradle.properties` makes Gradle substitute the `hermes-engine` project with `hermes-android` at that version (root `build.gradle.kts`). Local CocoaPods builds on main read the hand-bumped `sdks/hermes-engine/version.properties`, so the iOS runtime there can trail the compiler and the Android runtime. A stable branch pins `HERMES_VERSION_NAME` in `version.properties` (read by both platforms), the `hermes-compiler` dependency and a `sdks/.hermesv1version` tag for building Hermes from source (`scripts/hermes/bump-hermes-version.js`; the tag file exists only on stable branches), and the release commit switches Gradle to stable Hermes (`scripts/releases/create-release-commit.js` calls `setStableHermesForReleaseBranch`).
- **Why the coupling still bites.** Both sides compile the same JSI headers, so an ABI change in them breaks every Hermes binary built before it. When "the `IRuntime` JSI interface moved `ScopeState` from `Runtime` to `IRuntime`, changing the C++ ABI", Android crashed at startup with an `UnsatisfiedLinkError` (`45ceacc08f5`). A Hermes fix reaches a React Native release only through a new Hermes tag, and the release process stops until the branch has been bumped to it (reactwg `guide-release-process.md`).
- **Sources.** `hermes_source_type` (`sdks/hermes-engine/hermes-utils.rb`) puts local overrides and from-source builds before the published `hermes-ios` tarball, and when it finds no tarball falls back to building the branch named by `HERMES_STABLE_BRANCH` (still `250829098.0.0-stable` at the pin). Both platforms take `hermesc` from `hermes-compiler` (`HERMES_CLI_PATH`; RNGP's `PathUtils.detectOSAwareHermesCommand`).

**Design rule:** Evolve `ReactCommon/jsi` additively (rules in `runtime.md`). A change that alters its ABI needs a matching Hermes release before any branch that consumes prebuilt Hermes can take it, and main consumes prebuilt Hermes too.

## Third-party native dependencies

Folly, glog, boost, fmt, double-conversion, fast_float and SocketRocket are pinned in places that move together: `gradle/libs.versions.toml` (Android), `third-party-podspecs/*.podspec` plus the folly and SocketRocket versions in `scripts/cocoapods/helpers.rb` (iOS source builds), `scripts/releases/ios-prebuild/configuration.js` (the iOS prebuild, eight Apple slices including macOS, tvOS and visionOS) and `packages/rn-tester/Podfile.lock`. iOS takes boost, by tag, from React Native's trimmed copy (`react-native-community/boost-for-react-native`), Android from upstream boost. The platforms can differ (boost is `1_83_0` on Android and `1.84.0` on iOS), and nothing checks that the iOS source pins match the prebuilt ones, although the dependency facades report the `third-party-podspecs/` versions while the binary is built from `configuration.js`.

**Design rule:** Bump a native dependency in every pin in one commit. A minor or major bump is never picked onto a release branch, and a major one is a breaking change (`public-api.md`).

## The Gradle plugin and autolinking

- **Two plugins.** `com.facebook.react.settings` runs the config command from `settings.gradle` (`ReactSettingsExtension.autolinkLibrariesFromCommand`), since library projects must be included at settings time, and caches `build/generated/autolinking/autolinking.json` against a SHA-256 of the lockfiles and `react-native.config.js`. `com.facebook.react` then generates `PackageList`, the entry point and `Android-autolinking.cmake`, and registers codegen for the app, each library and pure C++ dependencies (`codegen.md`).
- **RNGP configures the whole build**, not only the app: repositories, forced versions and substitutions, JDK alignment, a namespace fallback for libraries that never apply the plugin, `debugOptimized` (debuggable Java, Release C++) and `BuildConfig` fields. Its tasks must not touch `project` when they run (that breaks Gradle's configuration cache) and must declare their ordering, not rely on evaluation order.
- **Autolinking.** Discovery is not React Native's job; linking is. Every integration consumes the JSON of `@react-native-community/cli config` (`dependencies[*].platforms.{ios,android}`, `project`, `reactNativePath`) from a replaceable command: `use_native_modules!(config_command)`, `autolinkLibrariesFromCommand(command = …)` or `autolinkLibrariesFromConfigFile`, and SwiftPM's `RCT_SPM_AUTOLINKING_CONFIG_COMMAND`, where autolinking plugins also serve frameworks with their own module system (`scripts/spm/__docs__/spm-autolinking-plugins.md`). Moving the CocoaPods script into core gave "an escape hatch for Framework authors to build on" (Blake Friedman, `c884d19a501`); RFC 0759 leaves autolinking to frameworks (`public-api.md`).

**Design rule:** Give linking a new input through the config JSON, so a framework that replaces the command can supply it.

## The Metro integration contract

Three React Native packages decide what an app's JavaScript becomes. `@react-native/metro-config`'s defaults, which a host CLI's framework defaults and the app's `metro.config.js` override, set the `react-native` main field and condition, the `android` and `ios` platforms, `inlineRequires`, the polyfills, run-before-main module and asset registry (`public-api.md`), and the internal call sites that symbolication collapses (path patterns in `packages/metro-config/src/internalCallsites.json`, which a moved file can stop matching). `@react-native/metro-babel-transformer` applies the app's Babel config, or else `@react-native/babel-preset`, and passes Metro's platform and transform profile as Babel caller data. Its `react-refresh/babel` step waits for a `hot` option that Metro's transform options lack, so it never runs: Fast Refresh sees only the exports `metro-runtime` registers, without hook signatures.

The profile decides what the engine receives (`packages/react-native-babel-preset/src/configs/main.js`). `hermes-stable` and `hermes-canary` keep classes, fields, `super()` and the `u` flag (expanding property escapes); `default` lowers all four. Every profile keeps destructuring, generators, `?.` and `??`, and lowers private methods and static blocks (taking their class's private fields with them), `#x in` checks, `async` and block scoping unless an `unstable_preserve*` custom transform option keeps them (Status). Release builds run `react-native bundle`, which defaults to `hermes-stable`; the bundle URLs of the hosts and of Fantom name no profile, so the dev server uses Metro's `default`.

**Design rule:** Judge a JavaScript construct's cost by the `hermes-stable` output that release bundles get, not by the source, a dev-server bundle or a Fantom benchmark, and check a preset change under both profiles.

## Releases and publication

- **Version lines.** Main is `1000.0.0` and never published (Resolution, above); nightlies publish from main daily (npm tag `nightly`, Maven `-SNAPSHOT`s); `scripts/releases/set-version.js` gives every published package one version and stamps the native version files.
- **Publication order.** Android artifacts are staged on Sonatype and the Apple prebuilds built before anything is released: "Releasing to Maven Central happens only after the Apple builds succeed" (`.github/actions/build-android/action.yml`). `scripts/releases-ci/publish-npm.js` then releases the Android artifacts, then the Apple ones, then publishes to npm, so npm never publishes a version before its Maven artifacts. CI tests what it publishes: Android jobs resolve the run's own Maven output through `react.internal.mavenLocalRepo`, and iOS jobs install the run's own tarballs. Every npm publish goes through `.github/workflows/publish-npm.yml`, because npm's Trusted Publishing allows one publishing workflow per package.
- **Never affect older releases.** When 0.71.0-rc.0 reached Maven Central, older apps whose builds declared `com.facebook.react:react-native:+` resolved it and broke; the postmortem's rule, "Releasing a newer version of React Native should never have an impact on users on older versions", produced the `react-android` and `hermes-android` coordinates and RNGP's forced versions.
- **Picks.** After RC1, a release branch takes fixes, patch-level dependency bumps and security fixes, never minor or major dependency bumps, CI or publishing changes, or multi-commit picks that conflict (reactwg `support.md`).

**Design rule:** Keep a build fix pickable: one self-contained commit, with no refactor, dependency bump or CI change bundled, and no dependence on a newer artifact layout, Hermes or third-party version than the target branch publishes.

## Toolchain and platform floors

| Constraint | Value at the pin | Where enforced |
|---|---|---|
| Android minSdk; `ReactAndroid`'s compileSdk and targetSdk | 24; 37 and 37 | `gradle/libs.versions.toml` |
| `minCompileSdk` for consumers | 34 | `ReactAndroid/build.gradle.kts` `aarMetadata` |
| SDK that shared Android sources compile against | 34, as in Meta's Buck build; newer constants come from `ReactAndroid/…/util/AndroidVersion.kt` | review |
| OkHttp source compatibility | 3.14.9, which downstream source builds use | `AGENTS.md`; CI `test_okhttp3` |
| NDK, CMake, AGP, Kotlin | 28.2.13676358, 3.30.5, 9.2.1, 2.4.21 (API 2.1 in RNGP) | version catalog, `ReactAndroid/build.gradle.kts`, `packages/gradle-plugin/react-native-gradle-plugin/build.gradle.kts` |
| JDK | 17; RNGP targets Java 11 bytecode so AGP can print a readable error | `ReactPlugin.checkJvmVersion` |
| iOS deployment target | 15.1 | `Helpers::Constants.min_ios_version_supported`, `scripts/spm/ios-deployment-target.js` |
| Xcode | `pod install` raises below 16.1; the release working group lists 26.0 from 0.87 (reactwg `support.md`) | `ReactNativePodsUtils.check_minimum_required_xcode` |
| CocoaPods, Ruby | `~> 1.13`, not 1.15.0 or 1.15.1; Ruby ≥ 2.6.10 | `private/helloworld/Gemfile`, root `Gemfile` |
| Node | `^22.13.0 \|\| ^24.3.0 \|\| >= 26.0.0` | `package.json#engines` |

- **Out-of-tree platforms** compile `ReactCommon` with their own toolchains (`change-management.md`).
- **Toolchain floors rise; the platform API floor stays down.** Toolchain floors rise in minors (0.87: Node 22, AGP 9, Kotlin 2.0+), but `minCompileSdk` stays at 34 because React Native's public ABI and sources need nothing newer than SDK 34, with the API dump (`ReactAndroid/api/ReactAndroid.api`) as the tripwire for raising it (Nicola Corti, `29e5f954c70`). Raising any floor is a breaking change, for a minor release (`public-api.md`).

**Design rule:** Compile shared Android code against SDK 34 and OkHttp 3.14.9: reach newer platform APIs through `AndroidVersion` constants, and run the OkHttp 3 job whenever OkHttp usage changes, devsupport included.

## Reviewing a build change

1. Which build descriptions does it touch, and did every sibling in the Build units table change with it?
2. Does it hold in both iOS modes and under SwiftPM? CI compiles core only through `Package.swift`, so build the CocoaPods source mode locally (RNTester on main). Does a new option warn when the prebuilt cannot honor it?
3. Does it change a layout- or ABI-affecting define, flag or toolchain setting, and through each build system's shared helper? Does it change `ReactCommon/jsi`'s ABI or a Hermes pin?
4. Did a public header gain an include? Is the target exported through prefab, the iOS module rules and the flags libraries compile with?
5. Does it change an artifact's name, layout or resolution? Are all five resolvers, already published artifacts and the prebuild cache keys (`hashFiles` in `.github/workflows/prebuild-ios-*.yml`) covered?
6. Does it raise a floor (SDK, iOS, Xcode, NDK, Kotlin, JDK, CocoaPods, Node) or bump a dependency's major version? Then it is breaking, for a minor release; a minor dependency bump is not breaking but also waits for one.
7. Is it pickable, and does it compile against OkHttp 3.14.9 and SDK 34?

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Prebuilt AARs from Maven (`react-android`, `hermes-android`) | default | Since 0.71; source builds only through `includeBuild` and dependency substitution |
| Voided or moved coordinates `com.facebook.react:react-native`, `:hermes-engine`, `:hermes-android` | legacy | No gate; RNGP substitutes them in every project |
| Merged `libreactnative.so` beside `libhermestooling.so` and `libjsi.so` | default | Since 0.76 |
| Per-library `.so` files and prefab targets | removed | In 0.76 |
| iOS prebuilt third-party dependencies (`ReactNativeDependencies`) | default | `RCT_USE_RN_DEP`, `1` unless set to `0`; falls back to source when the version has no artifact |
| Clang VFS overlay over the prebuilt headers | removed | Replaced by the `headers-spec.js` layout, which SwiftPM can consume (`headers-rules.md`) |
| `use_frameworks!` with React Native pods | gated | Podfile opt-in, handled by `resolve_use_frameworks`; no CI lane |
| Prebuilt dSYMs | gated | `RCT_SYMBOLICATE_PREBUILT_FRAMEWORKS=1` |
| React Native Maven mirror | default | `RCT_REACT_NATIVE_MAVEN_MIRROR_ENABLED` (every resolver), Gradle's `react.internal.reactNativeMavenMirrorEnabled`: on unless `false` or `0` |
| JitPack in every Gradle project | legacy | `includeJitpackRepository`: `true` "to avoid breaking user builds" |
| Hermes V1 from the Hermes repository, consumed by version | default | `version.properties`, `hermes-compiler`; the only Hermes from 0.87 (website `releases/branches.md`) |
| Bundled Hermes, built by React Native's own release | removed | No gate; replaced by Hermes V1 from the Hermes repository |
| Hermes built from source | gated | iOS: `RCT_BUILD_HERMES_FROM_SOURCE`, `REACT_NATIVE_OVERRIDE_HERMES_DIR`, `HERMES_COMMIT`; Gradle in this repository: `react.internal.useHermesStable` and `useHermesNightly` both set to `false` (main sets `useHermesNightly=true`, stable branches `useHermesStable=true`) |
| AGP 9 built-in Kotlin and new DSL in apps | gated | Off in the template and HelloWorld (`android.builtInKotlin=false`, `android.newDsl=false`) until AGP 10 |
| Babel output keeping private methods, static blocks, `async` and block scoping | experimental | `customTransformOptions` `unstable_preserveClassPrivate` (Hermes profiles only), `unstable_preserveAsync`, `unstable_preserveBlockScoping`; unset |

## Direction

- **iOS moves from CocoaPods to SwiftPM.** RFC 0994, an open proposal driven by the CocoaPods trunk becoming read-only, stages experimental support, dual support, default for new apps, deprecation and removal, and promises SwiftPM builds from source (the announced dates are in `evolution.md`, Stated intent). Build iOS integration on artifacts, layouts and scripts both consume, not on a podspec flag or a `post_install` step. RNTester stays a CocoaPods project because SwiftPM cannot yet build React Native from source.
- **iOS moves from source to prebuilt.** Prebuilt dependencies (0.80), prebuilt core with Expo (0.81), dSYMs (0.83), a header layout with no overlay, Release at `-O2`. Design iOS build work for the prebuilt first: anything decided at compile time needs a prebuilt answer.
- **Hermes keeps its own release line**, floated on main and pinned per branch. Build on the `com.facebook.hermes` coordinates, `hermes-compiler` and `version.properties`, and keep JSI changes additive so a Hermes release can follow.
- **JavaScript is lowered less for Hermes V1.** Keeping classes for Hermes "has been proven in production experiments" (`d5278940ab9`), destructuring is kept too, and private members, `async` and block scoping have experiments (Status). Write core JavaScript for what Hermes V1 runs natively.
- **Android tracks the toolchain and holds the platform floor** (Toolchain and platform floors). Adopt the current toolchain without raising a platform API floor.
- **Frameworks build on seams, then upstream.** Replaceable autolinking commands, SwiftPM autolinking plugins and R9's allowlist of private headers serve frameworks (Expo first), and framework build optimizations land upstream: the Android codegen precompiled header "was added to Expo in SDK 56" (`7ca1b42002c`), and iOS `-O2` replaced an app-level workaround. Extend a framework-facing seam rather than add a framework-specific path.
