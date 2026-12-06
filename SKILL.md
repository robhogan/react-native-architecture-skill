---
name: react-native-architecture
description: |
    React Native's core architecture and the design principles behind it — the bridgeless runtime (ReactHost and ReactInstance, JSI, Hermes, the JS and UI threads, RuntimeExecutor and CallInvoker), the event loop (RuntimeScheduler, microtasks, "update the rendering"), Fabric (immutable shadow trees, the commit, State, commit hooks, React's persistent host config), mounting (the C++ differ, view flattening, the iOS and Android mounting layers), events (EventEmitter, EventQueue, beats, priorities, EventTarget dispatch), TurboModules and codegen, components and props, Yoga and text, animation (Animated, the native driver, AnimationBackend, setNativeProps), web APIs (DOM nodes, observers, performance), DevTools (jsinspector-modern, CDP), the public API, build and distribution, the Android and Apple platform layers, testing (Fantom), and change management (feature flags, release levels, legacy-architecture removal). This is the STARTING POINT for designing, reviewing or debugging any change to React Native core — read it before proposing an approach, not after. Triggers on any work in react/react-native (formerly facebook/react-native) or its `packages/*`: "add a prop to View", "add a native module", "add a native component", "commit from native", "this crashes at teardown", "why is this render slow", "add a feature flag", "add a web API", "events arrive late", "is this a breaking change", "deprecate this API", "review this React Native PR", "design X in React Native", plus anything touching ReactCommon, ReactAndroid, React/ or ReactApple/ (iOS), ReactCxxPlatform, Libraries/, src/private, the synced renderer, ShadowTree, UIManager, Scheduler, MountingCoordinator, Differentiator, RuntimeScheduler, EventEmitter, TurboModule, react-native-codegen, Yoga, Animated, jsinspector-modern, dev-middleware, ReactNativeFeatureFlags or Fantom.
---

# React Native core architecture

> **Provenance.** Derived from `react/react-native` at [`64af2293efd22d126f405212f29d596531b894ef`](https://github.com/react/react-native/commit/64af2293efd22d126f405212f29d596531b894ef) — `main` after the 0.89 branch cut (0.88 the latest stable, 0.89 in release candidates; code that landed after the cut ships in 0.90 unless picked), committed **2026-12-04**, last verified **2026-12-05**. Covers this file and everything in `references/`. Before updating it, read [Maintaining this skill](#maintaining-this-skill).

React Native is **React's rendering model hosted on native platforms**: a JavaScript engine on its own thread runs React, a shared C++ core turns React's trees into native views on the platform's UI thread, and an ecosystem compiles against every layer in between. Every architectural decision falls out of that sentence. Before you design anything here, internalize the problem shape:

- **Two heaps, several threads.** JS values live in one engine's garbage-collected heap and may only be touched by the thread holding the runtime. Host views (UIKit, Android `View`s) may only be touched on the platform's main thread. The C++ core between them runs on whichever thread calls it. The bugs that hurt most are a value used on a thread it doesn't belong to, or a reference that outlives what it points into: they crash, rarely, and rarely reproduce.
- **React leads.** React renders concurrently: it builds trees it may throw away, commits atomically and schedules work by priority. The host supports that model — persistent immutable trees, atomic commits, an event loop with web semantics — rather than the other way round.
- **The frame is the budget.** Anything on the UI thread competes with scrolling and gestures; anything on the JS thread competes with React. Work happens off the main thread by default, and every synchronous wait is a deliberate choice that names the thread that blocks.
- **Consumers you can't see.** Meta's apps run `main`. Libraries, frameworks (Expo), and out-of-tree platforms compile against React Native's JS, C++, Objective-C and Kotlin surfaces, and JS bundles routinely run against older native binaries (over-the-air updates, dev builds). Compatibility and staged rollout are architectural constraints, not release process.
- **Every platform from one core.** Shared C++ holds the renderer, layout, scheduling and most new APIs, so iOS and Android behave the same and a C++-only host can exist (`ReactCxxPlatform`, which runs the Fantom tests).

## The architecture

```
App integration: RCTReactNativeFactory (iOS) · DefaultReactHost (Android) · ReactCxxPlatform's ReactHost
        │
        ▼
ReactHost (cheap, long-lived) ──owns──► ReactInstance (replaced on reload)    ReactCommon/react/runtime/ReactInstance.cpp
   jsi::Runtime (Hermes V1): one holder at a time, the JS thread or a borrower  ReactCommon/jsi/jsi/jsi.h
   RuntimeScheduler: task → microtasks → "update the rendering"                ReactCommon/react/renderer/runtimescheduler/
   BufferedRuntimeExecutor, CallInvoker: native → JS work, as tasks            ReactCommon/react/runtime/, ReactCommon/callinvoker/
        │
JS thread: React, a persistent-mode host config synced from react/react       Libraries/Renderer/implementations/ReactFabric-*.js
        │  nativeFabricUIManager: createNode · cloneNodeWith* · completeRoot     ReactCommon/react/renderer/uimanager/UIManagerBinding.cpp
        ▼
ShadowTree::commit — from any thread                                           ReactCommon/react/renderer/mounting/ShadowTree.cpp
   transaction(oldRoot) → state reconciliation → commit hooks → layout (Yoga) → revision check → seal → install
        │  React commits mount at "update the rendering"; native commits mount at once, with any queued React commit
        ▼
MountingCoordinator → Differentiator (C++): diff two revisions, flatten views ReactCommon/react/renderer/mounting/
        │  ShadowViewMutations: Create · Delete · Insert · Remove · Update
        ▼
Platform mounting
   iOS: pull and diff on the main thread → RCTMountingManager → component views  React/Fabric/Mounting/RCTMountingManager.mm
   Android: pull and diff on each committing thread; FabricMountingManager (JNI)
     builds an IntBufferBatchMountItem → ViewManagers on the UI thread          ReactAndroid/src/main/jni/react/fabric/, …/fabric/mounting/
        │  touches, scrolls, layout changes
        ▼
EventEmitter (any thread) → EventQueue (coalesces) → EventBeat → one RuntimeScheduler task → React dispatch
                                                                                ReactCommon/react/renderer/core/

Beside the render path
   JS ⇄ TurboModules (nativeModuleProxy; codegen'd from typed specs) ⇄ native queues
      ReactCommon/react/nativemodule/, packages/react-native-codegen/
   Animation: Animated's native driver (C++), AnimationBackend → commits, direct view writes
      ReactCommon/react/renderer/{animated,animationbackend}/
   DOM nodes and performance read the revision JS sees; gated observers hook commits and mounts
      ReactCommon/react/renderer/{dom,observers}/, ReactCommon/react/performance/
   DevTools: jsinspector-modern mirrors ReactHost, ReactInstance and the runtime as CDP targets
      ReactCommon/jsinspector-modern/, packages/dev-middleware/
   Feature flags: one config generates C++, Kotlin and JS accessors, frozen at first read
      scripts/featureflags/
```

Paths are relative to `packages/react-native/`, except those that start with `packages/` or `private/`, which are relative to the repository root. Where the code lives:

| Code | Where |
|---|---|
| Public JS entry point and its types | `index.js`, `index.js.flow`; the shipped types are generated into `types_generated/` (not committed), and `ReactNativeApi.d.ts` is their committed snapshot |
| JS implementation | `Libraries/` (the legacy location) and `src/private/` (where new code goes) |
| React's renderer | developed in react/react's `packages/react-native-renderer` and synced into `Libraries/Renderer/implementations/`; it imports React Native only through `react-native/react-private-interface` (`src/react-private-interface.js`) and `react-native/setup-env`, which makes environment setup run first |
| Shared C++ | `ReactCommon/` (renderer, runtime, scheduler, TurboModule core, JSI, Yoga, jsinspector-modern) |
| Apple and Android shells | `React/`, `ReactApple/`, `Libraries/*/` (iOS); `ReactAndroid/` (Kotlin, JNI) |
| C++-only host | `ReactCxxPlatform/` |
| Codegen, DevTools servers, build tooling | `packages/react-native-codegen`, `packages/dev-middleware`, `packages/community-cli-plugin`, `packages/gradle-plugin`, `scripts/` |
| Fantom test runner | `private/react-native-fantom` |

Two rules follow from the diagram alone:

1. **Structure and props flow one way.** React produces them, a commit makes them immutable, the differ turns them into mutations and the platform applies them. Mounting never feeds back into the tree; what native code needs to keep goes back through an explicit channel (State, a commit hook, an event). The one bypass is Android's mount-time override of direct animation writes (§3).
2. **Threads hand each other values, not access.** A committed revision is immutable, so any thread can read it. The runtime has one holder at a time and host views have the main thread; work reaches either as a task, or as a coordinated borrow of the runtime.

---

## The twelve principles

The first five are about correctness: a race, an update lost to the next React commit, a JS value outliving its runtime. The next four are about where code lives and what it costs per frame and at startup. The last three are about how a change reaches users. Correctness comes first, but the last three are where most review comments land: a sound change still fails review if it breaks an app, a library or a binary that nobody on the team can see.

### Correctness

#### 1. Confine what isn't thread-safe; values cross threads, access is handed over

- `jsi::Runtime` "cannot be used safely from multiple threads at once" (`jsi.h`). React Native gives it one holder at a time: the JS thread, or a thread that borrows it through `RuntimeScheduler::executeNowOnTheSameThread`, which parks the JS thread and runs a whole tick, React's render and commit included, on the borrowing thread. Other threads reach it only by scheduling a task (`RuntimeExecutor`, `CallInvoker`).
- A TurboModule converts its arguments on the runtime's holder; only converted native values cross to a native queue, and results come back as tasks.
- The shadow tree is the deliberate exception: committed revisions are immutable, so any thread may read one without locks, and any thread may commit a new one (principle 2). What stays shared and mutable (families, emitters, registries) is locked or atomic.

**Design rule:** Name the thread for every new callback, piece of state and destructor. Outside objects the runtime owns, never keep a `jsi::Runtime&`, `jsi::Value` or `jsi::Function` for later or for another thread: take a `CallInvoker` or `RuntimeExecutor`, convert values before you dispatch, and check for runtime access, never for thread identity. Don't make the JS thread wait for main: capture UI state at setup or dispatch asynchronously. Never hold a lock across a call that can re-enter JS, commit, or wait for the main thread (`references/runtime.md`, `references/apple.md`).

#### 2. Shadow trees are immutable values, advanced by atomic commits

Fabric keeps one persistent shadow tree per surface. "Persistent" is meant in the functional sense: a change clones the path from the changed node to the root and every child of a node on that path, since a new parent clones each child whose Yoga node the old parent owned, and shares everything below them, by pointer, with the previous revision. Nodes are mutable only until the commit that installs them, then sealed (`Sealable`, enforced in debug builds); families, mounted flags and Yoga owner pointers stay mutable by design.

A commit is an optimistic, re-runnable transaction. `ShadowTree::commit` runs a function of the old root without holding the revision lock, reconciles State (for React commits), runs commit hooks, lays out, and installs the result only if no other commit got there first; otherwise it runs everything again against the winner. Readers (mounting, JS, other committers) only ever see whole revisions, and layout runs inside the commit, so every committed revision is laid out. A component instance's identity is its `ShadowNodeFamily`; a node pointer names one revision of it and goes stale with the next clone.

**Design rule:** Never mutate a node that can be reachable from a committed revision — no `const_cast`: clone the path inside a transaction (`cloneTree`, `cloneMultiple`) and commit. Transactions, commit hooks and measure functions can run several times, on any thread, inside `ShadowTreeRegistry`'s shared lock (hooks also inside the hook list's): write each as a pure function of what it is handed that never commits, visits the registry, registers a hook, emits an event or waits on another thread, and put side effects in `shadowTreeDidCommit`. Key long-lived references on the family, never on a node pointer (`references/fabric.md`).

#### 3. React leads; native changes travel through explicit channels

Fabric is React's persistent-mode host (`supportsPersistence`), and React owns structure and props. Each React commit is based on the nodes React's fibers hold, not on the mounted revision, and replaces the root's children wholesale. So a change made natively between two React commits survives the second only through a channel built for it:

- **State**, which React commits pick up through state reconciliation (a `ScrollView`'s content offset): the family keeps the newest state, and states progress linearly even when trees don't.
- **A commit hook** that re-applies values from a registry to the commits built from React's nodes, as the animation backend's does with `AnimatedPropsRegistry`.
- **Runtime shadow node reference updates**, which re-point React's handles at the clones React Native made itself, so React's next clone starts from them ([Active seams](#active-seams) says on which threads).
- **An override at mount**: on Android, the mounting layer keeps each view's last directly written `transform` and `opacity` and applies them over React's later commits until the view is deleted.
- `setNativeProps_DEPRECATED`, a legacy merge kept for the old API.

Only React changes structure. The DOM API that JS sees has no structural mutation for the same reason, and React features reach React Native through the synced renderer, not around it.

**Design rule:** Put native-owned data in State (`updateState`, with callbacks that are safe to run more than once) and native-owned prop values in a registry that a commit hook re-applies. Never change tree structure from native code, never expect a native commit to survive React's next one on its own, and never add a JS API that mutates the host tree or another override at mount. What React needs from the host goes through the host config and `react-native/react-private-interface` (`references/fabric.md`, `references/animation.md`).

#### 4. The event loop owns ordering

`RuntimeScheduler_Modern` is React Native's JS event loop, designed after the HTML event loop (RFC 0744). Every native-to-JS entry point — events, TurboModule callbacks, timers, React's own scheduling — becomes a task in one priority queue ordered by deadline. A tick runs one task, drains the engine's microtasks, then "updates the rendering": event timing, observers, and the deferred hand-off of React commits to the platform. Consequences that a change must respect:

- **A task and its microtasks paint together, unless a native commit lands mid-task.** React commits are marked `mountSynchronously = false` and reach the platform only at the rendering step, so `useLayoutEffect` updates land in the same frame. Native commits (state updates, the animation backend's layout frames) mount at once, and because mounting takes the newest revision, they take any queued React commit with them.
- **JS reads one revision per task.** Commits can happen on any thread, but the DOM APIs, `measure*` and the observers read through `ShadowTreeRevisionProvider`, which captures a revision lazily per task and advances it only on React's own commits: reads are consistent, though not necessarily the newest (`findNodeAtPoint` and `getRelativeLayoutMetrics` still read the newest).
- **Startup is ordered.** Bindings the bundle reads are installed before it evaluates, and calls into JS made through the buffered executor or a `CallInvoker` wait, in order, until the bundle has run.
- **Priority is a deadline, and yielding is cooperative.** The queue orders by deadline alone, so order holds only within one channel at one priority, and input waits behind every immediate task the platform submitted first (event beats, timers and device events all enter at `ImmediatePriority`). Running work yields only when something with an earlier deadline arrives or a synchronous borrow is waiting.
- **An escaping error is fatal.** An error that escapes a task or one of its microtasks drops every queued task and pending rendering update before the error handler runs.

**Design rule:** Every new native-to-JS path is a task: schedule it through the `CallInvoker` or the instance's buffered executor, never by posting to the JS message queue thread or calling a raw `RuntimeExecutor`. Put work that must appear together in one task and its microtasks, keep work that must stay ordered in one channel at one priority, read the tree from JS only through `ShadowTreeRevisionProvider`, and when X must happen before Y, give the loop what it needs to order them rather than adding a flush (`references/event-loop.md`).

#### 5. Lifetimes are explicit across heaps and threads

C++ objects referenced from JS (host objects, `NativeState`) and JS values held by C++ can form cycles that no garbage collector can see, and every JSI value must be gone before its runtime is destroyed. So React Native makes ownership explicit:

- Objects the runtime owns (host objects, `NativeState`, TurboModules) may hold JS values. Other native code that keeps a JS value past a call doesn't own it: `AsyncCallback`, `AsyncPromise` and `LongLivedObjectHandle` (`ReactCommon/react/bridging/`) root the value in a runtime-owned collection that teardown clears, and give native code a weak handle to it. Events name their target weakly and pin it only for one dispatch.
- Work arriving after teardown is dropped, not run: that is the `CallInvoker`'s and the buffered executor's contract. The unbuffered `RuntimeExecutor` holds a raw scheduler pointer and Fabric's executor a strong one; both rely on teardown order.
- The runtime is destroyed on the JS thread, or after the JS thread has stopped, with JSI-holding objects destroyed first.
- Shadow nodes and their State die where the last reference drops: in the garbage collector, on a committing thread, or on the iOS main thread inside the mounting coordinator's lock.

**Design rule:** For every new object, say who owns it, what it keeps alive and on which thread it dies; anything a node, State or task owns can die on any thread, so its destructor stays cheap: it posts nontrivial work to its owner's queue, as `jsi.h` advises host objects to, and never blocks, calls into JS or takes a lock another thread can hold for long. Release JS values through their holder, or inline only with runtime access in hand, never because the current thread is the JS thread. Capture instances, schedulers, modules and views weakly in anything that another thread runs or that can outlive them (`executorFromThis()`, `jni::make_weak` in `TurboModuleManager`), and never give a thread you start the object whose destructor stops it. Make work that arrives after teardown a no-op, and test it (`references/runtime.md`, `references/native-modules.md`).

### Structure and cost

#### 6. One C++ core; platforms adapt and draw

React Native's top priority is to match the expectations people have of each platform, so it "renders to platform primitives" and ranks native look-and-feel above cross-platform consistency; it builds its core in cross-platform C++ "to promote parity across platforms" (React Native team principles, 2020). The renderer, layout, diffing and view flattening, the event pipeline, the event loop, the C++ Animated driver, the web APIs and the DevTools backend live in `ReactCommon`. Platforms inject what only they have: the JS engine (`JSRuntimeFactory`), threads, timers, error sinks, bindings, platform services through `ContextContainer`, and `platform/{ios,android,cxx}` implementations of shared C++ classes. Some layers still live once per host — the development loop's client, the networking modules, Android's image loading — so a change there lands in each host. Core binaries never depend on app-generated code, so they can ship prebuilt.

**Design rule:** Put semantics that must agree across platforms in `ReactCommon` C++, behind an interface, a `ContextContainer` entry or a `platform/<name>` implementation, and wire all three hosts (iOS, Android, `ReactCxxPlatform`) so Fantom keeps building. Keep how a component looks and feels on each platform in its shell, put a platform-only prop in the `HostPlatform*` types, and don't draw what the platform draws: a new visual capability maps onto platform views and APIs (`references/runtime.md`, `references/mounting.md`).

#### 7. Asynchronous by default, synchronous where the frame needs it

The bridge was asynchronous, batched and serialized (`references/evolution.md`), and its blocking module methods (since 2017) went only from JS to native, on serialized arguments. The New Architecture keeps asynchrony as the default and adds synchronous paths for callers that need an answer within the frame: synchronous TurboModule methods, synchronous layout reads from `useLayoutEffect`, and (experimental) synchronous event delivery, which renders on the UI thread by borrowing the runtime through `executeNowOnTheSameThread`. Each one blocks a thread: `EventBeat::requestSynchronous` blocks both the UI and JS threads until it finishes, and during a synchronous call from the UI thread a garbage-collection pause on the JS thread is a dropped frame. The UI thread doesn't wait for JS to run by default.

**Design rule:** Schedule through the event loop by default. Add a synchronous path only for a caller that needs the answer in the same frame, and state which thread blocks on which. A spec method that returns a value is synchronous, so return one only for cheap, thread-independent work; anything that blocks or belongs on another queue returns a Promise (`references/event-loop.md`, `references/native-modules.md`).

#### 8. Work proportional to the change

Structural sharing is what makes immutability affordable. Pointer equality marks an unchanged subtree, so state reconciliation, the mounted-flag walk and the differ skip it, from one level below the changed path. Yoga's layout caches live on the nodes, but React's clone protocol ([Active seams](#active-seams)) appends the children of each changed ancestor again, which dirties it, so a React commit lays out the whole changed path again. React diffs props in JS and sends only the difference; platform views diff against what they last applied; high-rate events (scrolls, moves) coalesce to the latest value per target. The costs are on the changed path and the children of each node on it: every change clones those nodes (their children vectors and Yoga nodes), and a commit that loses a race re-runs its transaction, hooks and layout, so a thread that commits every frame can starve a slower committer.

**Design rule:** Keep unchanged subtrees pointer-identical: return the input root from a hook or transaction that has nothing to do, and clone through `ShadowNode::clone` with the default fragment so React's next clone keeps layout caches. Keep per-node work out of the commit's loops, which run for every cloned node in every attempt; from another thread, commit only what changes layout and write paint-only values to views directly, as the animation backend does; and coalesce or gate high-rate streams at their source (`references/fabric.md`, `references/layout-text.md`, `references/events.md`).

#### 9. Lazy at startup, batched across language boundaries

Startup pays only for what the first screen uses: TurboModules are created on first lookup per instance, component view classes and core's view managers are resolved by name when first needed, the `react-native` entry point's exports are getters, and most globals are installed lazily through `polyfillGlobal`. Each crossing between languages has a fixed cost that dominates small operations, on Android above all: mount instructions travel as packed int and object buffers (`IntBufferBatchMountItem`), native-backed objects are built from C++, and prop parsing is engineered for cost (no string hash maps, a fixed key order). Eager setup is for state that JS reads synchronously but only another thread can produce, captured before JS runs, and every surface pays for it.

**Design rule:** Create nothing until it's used, unless later use needs a synchronous hop to another thread; then capture it at setup and measure it. No eager `require` in an entry point, no per-node object for a feature most nodes don't use. Batch JNI and JSI crossings where the caller allows, keep the rest off the JS thread, and measure a hot-path change before and after in an optimized build: on a device for native code, since open-source Fantom runs debug native code (`references/testing.md`, `references/mounting.md`, `references/android.md`).

### How changes reach users

#### 10. Web semantics where a standard exists

When a web standard covers a capability and suits React Native's model, React Native implements a documented subset of it over Fabric's data instead of inventing an API: the event loop and microtasks, read-only DOM nodes on refs with layout and traversal (RFC 0607), W3C `EventTarget` event dispatch, Web Performance APIs on one clock shared with native timestamps, CSS values parsed per spec, `structuredClone` and `DOMException`; the observers and imperative listeners are still gated ([Active seams](#active-seams)). Deviations are commented where they happen — `performance.now()` counts from system boot rather than app start (`NativePerformance::now`) — and new ones are deliberate and pinned by tests; an uncommented deviation is a bug, and older code has some.

**Design rule:** When a web standard covers what you're adding and suits React Native's model, implement its subset: copy names, algorithms and error behavior from the spec, throw for unsupported options, prefix React Native-only options and members of standard interfaces with `rn` (a component's own ref methods, such as `Text`'s `getTextLayout()`, aren't), and comment each deviation where it happens and pin it with a test. Fix a narrow deviation in place, as a fix; gate a large change in semantics as §11 does; and keep a deviation apps depend on as the default behind an opt-in conformance mode, as Yoga's errata (`YGErrataAll`) do (`references/web-apis.md`, `references/event-loop.md`).

#### 11. Risky behavior changes ship behind flags, from one codebase

Meta runs `main` and the same source ships to open source; the differences are flag values, release-level presets and build configuration, not forked code. One config, `scripts/featureflags/ReactNativeFeatureFlags.config.js`, generates C++, Kotlin and JS accessors whose values freeze at first read; common flags share one process-wide provider, and JS-only flags read a JS override. A flag's `defaultValue` (alongside an `expectedReleaseValue`, a `purpose` and an `ossReleaseStage`) is today's behavior and what Meta's providers, Fantom and custom hosts run. An open-source app picks a release level at its entry point (stable by default), and a common flag's stage, plus hand-written stable overrides for a few flags, decides what each level runs on each platform. Changes that flags can't reach take the same path through build switches: opt in, interoperate, default, freeze, only, remove — the New Architecture went from opt-in in 0.68 to the only architecture in 0.82.

**Design rule:** Gate each independently revertible change that is risky at scale behind its own flag, whose `defaultValue` is today's behavior until a later change flips it — a common flag if open source should stage it, since a JS-only flag's stage does nothing — regenerate the accessors in the same commit, test both values where the code runs (`@fantom_flags` covers C++ and JS), and keep the old path intact until the flag is deleted in behavior-neutral steps. A narrow fix, or an addition that changes nothing existing, ships without a flag; an unfinished API is named `unstable_` or hidden behind a `release` flag. The changelog describes what open source runs: `[Internal]` until a release level turns the change on. Never read a flag before its provider is installed, never offer one as app configuration, and never extend a path that is frozen or being removed (`references/change-management.md`).

#### 12. Contracts are explicit, generated and additive

Every boundary that someone else compiles or runs against is declared, generated or snapshotted, and evolves by addition:

- **The JS/native boundary.** For modules and codegen'd components, one typed spec (Flow or TypeScript) is the source of truth: codegen lowers it to one schema and generates the C++ method map, the Objective-C protocol, the Java abstract class, and for components the props, event emitters, shadow nodes and the JS static view config. Core's oldest host components (`View`, `Text`, `ScrollView`, `TextInput`, `Image`) have no spec: their hand-written view configs and C++ props are the contract. C++ and Java implementations conform at compile time, Objective-C ones only get a warning, and unsupported constructs fail at build time. JS bundles run against older native binaries, so a new method stays optional, in the spec and in any hand-written refined interface, and feature-detected until no supported binary lacks it (C++ must still implement it), and a type or arity never changes in place. Generated names, signatures and nullability are themselves API.
- **The public surface.** JS is public through an `index.js.flow` export or a named entry point, not whatever path resolves; Kotlin through its visibility; C++ through a header's guard tier, which binds only builds that arm it; every shipped Objective-C header is public unless named private. Each surface is recorded in a committed, regenerated snapshot (`ReactNativeApi.d.ts`; the C++ and Objective-C snapshots in the repository root's `scripts/cxx-api/api-snapshots/`; `ReactAndroid/api/ReactAndroid.api`). Instability is declared in the name or annotation (`unstable_`, `experimental_`, `@UnstableReactNativeAPI`, `@FrameworkAPI`, guard headers).
- **Removal is staged.** Deprecate with a named replacement where one exists, keep the API through at least the next stable release, compile out behind an opt-in where a whole subsystem goes, then delete — after searching for users outside the repository and in the synced renderer. A removed JS export leaves a development-time error behind for at least two releases; removed members and props simply go.

**Design rule:** Change a boundary through its spec, all of its hand-written representations together, or its declared surface, never through glue or a path that happens to resolve; where no generator exists (MapBuffer keys in C++ and Kotlin, `references/android.md`; the dev-server client in each host), change every copy in one commit and test both sides. Grow it by addition (optional methods, new root exports, default bodies on new interface members), regenerate the snapshots in the same commit — the native snapshots include the code generated from core's specs, so a core spec edit changes them too — and treat an unintended snapshot diff as a bug, and remove only through staged deprecation (`references/codegen.md`, `references/public-api.md`).

---

## Direction

Weighed by the evidence of years of commits, RFCs and releases, not by what changed last month:

- **One architecture, then subtraction.** The New Architecture is the only one (since 0.82), Hermes V1 is the only in-core engine, Fabric the only renderer and `EventTarget` the only event dispatch. What remains is removal: legacy classes are deprecated, stubbed and deleted class by class (RFC 0929, an open proposal the code already follows), while the interop layers stay until an unsettled date ([Active seams](#active-seams)). Build on TurboModules, codegen and Fabric component descriptors; never extend legacy or interop code.
- **Shared logic moves down into C++; shells modernize in place.** C++ Animated replaced the platform drivers as the default and new web APIs are C++-only TurboModules, while an experiment moves JS style processing into C++ (native CSS parsing). The Android shell has been converted to Kotlin rather than moved, and new Android code is Kotlin and `internal` by default.
- **The web as the API design.** Each year adds a standard (§10), as a spec subset with documented deviations.
- **A smaller, explicit surface.** Deep imports go away, C++ headers declare a tier, and Android's API is `explicitApi()` and snapshotted (§12). A second Lean Core round deprecates modules and components, many of them platform-only, that another core API or a community package covers (`Touchable*` gives way to `Pressable`), and RFC 0759 assigns tooling to frameworks.
- **One blessed default behind an open seam.** JSI keeps the engine replaceable while core builds and tests against Hermes V1; CDP keeps debuggers replaceable while React Native DevTools is the only supported one; prebuilt binaries are the default on both platforms while source builds stay possible. Keep seams neutral, but don't add a second permanent implementation behind one: a replacement runs beside the current one only behind a flag while it rolls out, as C++ Animated did beside the platform drivers.

`references/evolution.md` has the record behind this, including stated intentions that have no code yet.

## Designing a change to React Native core

Work through this before writing code. It's roughly the order a reviewer will ask about.

1. **Does it belong in core, and which layer owns it?** A component or module that works on one platform only, or that a cross-platform core API, a web API or a community package already covers, stays out of core. Otherwise: JS (new code in `src/private/`), React's renderer (react/react), shared C++ (`ReactCommon`, for semantics that must agree across platforms, §6), a platform shell, or build and tooling. If the area has a mechanism in [Active seams](#active-seams), build on the one it is converging on, not the one being removed.
2. **Which thread runs each part, and which thread destroys each object?** Can it run on the UI thread while a synchronous event or `invokeSync` holds the runtime? Does anything wait on another thread, or hold a lock while calling out, and through which primitive? Does new state belong to the process, the host (survives reload) or the instance (dies with the runtime) (§1, §5)?
3. **Does it touch the shadow tree?** Is each transaction, hook and measure function a pure function of its input that never commits or waits? Is identity a family? Does native-owned data survive React's next commit (§2, §3)?
4. **Does it call into JS?** As a task through the `CallInvoker` or the buffered executor, at the lowest priority that meets the need, in one channel with anything it must stay ordered with. What happens before the bundle has run, after teardown, and when an earlier task throws and the queue is cleared (§4, §5)?
5. **When does it become visible?** With React's commit at "update the rendering", or immediately, taking any queued React commit with it? Does JS read a consistent revision (§4)?
6. **What does it cost per frame, per commit, per node, and at startup?** Is it lazy, batched across JNI and JSI, and benchmarked (§8, §9)?
7. **Does it cross the JS/native boundary?** Spec first, generated code, additive; does it work with newer JS on an older binary, and does every C++ and Objective-C implementation of the spec still build, in libraries and out-of-tree platforms too (§12)?
8. **Does it add a prop or an event?** Follow `references/components.md`'s checklist, or `references/layout-text.md`'s for a prop only Yoga reads: every representation agrees, a `View` prop that the platform applies stops its view being flattened away, and the view resets when the prop goes away or the view is recycled. A new event decides on both platforms whether it coalesces and which category it has (`references/events.md`).
9. **Is there a web standard for it, and does it suit React Native's model (§10)?**
10. **Can it break something at scale?** Then it ships behind a common feature flag (§11): say which OSS release stage it starts at and what each audience then runs (each open-source level on each platform, Meta and Fantom from the default).
11. **Is it public API, or does it change one?** Which surface, which snapshot (and the hand-written legacy TypeScript types), which stability name; is it breaking for Kotlin or Swift callers or overriders, for C++ reaching it through JNI, or for libraries, frameworks or out-of-tree platforms (§12, `references/public-api.md`, `references/android.md`, `references/apple.md`)?
12. **Does it build everywhere it must?** CMake and prefab, podspecs and `Package.swift`, prebuilt and from source, Meta's Buck build and the dependency floors that downstream source builds use, header includes that change what libraries compile (`references/build.md`).
13. **How is it tested?** Runtime JS and C++ behavior through Fantom integration tests on the public API, with `@fantom_flags name:*` for both flag values (Jest only for iOS-only JS, which Fantom can't run); pure C++ with gtests; mounting against `StubViewTree`; commit semantics with commits from more than one source; Kotlin and Objective-C with JVM tests, XCTest or RNTester. The test plan lists the commands run, their results and the checks not run, including what only Meta's build exercises (`references/testing.md`).

## Anti-patterns

| Anti-pattern | Why it's wrong | Do instead |
|---|---|---|
| Keeping a `jsi::Runtime&`, `jsi::Value` or `jsi::Function` for later or for another thread | A data race on a runtime that isn't thread-safe; a value that outlives its runtime crashes at teardown | A `CallInvoker`; `AsyncCallback`, `AsyncPromise` or `LongLivedObjectHandle` for JS values (§1, §5) |
| Posting JS work straight to the JS message queue thread | Skips the event loop: no microtask checkpoint, no rendering update, no ordering with other tasks | A task through the `CallInvoker` or the buffered executor (§4) |
| A synchronous hop to the main thread from JS (`dispatch_sync`, a blocking wait) | Deadlocks against synchronous rendering and events, which borrow the runtime from the main thread, and against a main thread blocked on a lock the JS thread holds | Capture UI state at setup (main-queue setup) or dispatch asynchronously; `RCTUnsafeExecuteOnMainQueueSync` only as a last resort on iOS, holding no lock (on tvOS it is a plain `dispatch_sync`); Android and the C++ host have no safe JS-to-UI wait |
| Non-urgent native-to-JS work at `ImmediatePriority` (`scheduleWork`, a `CallInvoker::invokeAsync` with no priority, a typed `EventEmitter` emit) | It sorts ahead of everything not yet expired and makes a concurrent render yield | The lowest priority that meets the latency need; for a stream, one pending notification that JS drains |
| Process-wide state for something that belongs to a host or an instance | A process can run several `ReactHost`s, and each reload replaces the instance | State on the host (survives reload) or the instance (dies with the runtime); feature flags are deliberately process-wide |
| `const_cast` on a node from a committed revision, or a transaction, commit hook or measure function with side effects | Races mounting and other committers; transactions and hooks re-run, on any thread, inside shared locks | Clone the path inside a transaction that is a pure function of its input; side effects in `shadowTreeDidCommit` (§2) |
| A C++ registry keyed on `ShadowNode` pointers | Stale after the next clone, and it keeps old revisions alive | Key on `ShadowNodeFamily` (§2) |
| Changing structure or props natively and expecting the change to survive React's next commit | React bases its commit on the nodes it holds and replaces the root's children | Structure only from React; native-owned data in State; native-owned prop values in a registry a commit hook re-applies (§3) |
| Reading `ShadowTree::getCurrentRevision()` for a JS-facing API | The revision can change in the middle of a JS task | `ShadowTreeRevisionProvider` (§4) |
| Logic that must agree across platforms written in a platform layer, or a platform `#ifdef` in shared C++ types | Platforms drift, and every host computes it again | Shared C++ behind `HostPlatform*` types, `platform/<name>`, an interface or a `ContextContainer` entry (§6) |
| Eager initialization without a stated reason (`needsEagerInit`, work in `+load` or a module initializer, an eager `require` in an entry point) | Every surface pays for it at startup | Lazy by default; eager only for state JS reads synchronously but only another thread can produce, or a measured win (§9) |
| Adding a prop to only some of its representations, or assuming a node has a host view | Representations are kept in sync by hand, and flattening removes views while recycling reuses them | The prop checklists in `references/components.md` and `references/layout-text.md`; compare against what the view last applied |
| Changing a spec method's arity or a type in place | Newer JS runs on older binaries and breaks at runtime | Add an optional method and feature-detect it (§12) |
| Hand-editing generated output: codegen, flag accessors, API snapshots, the synced renderer | Overwritten by the next generation, and drifts from its source | Change the source (spec, flag config, Flow types, react/react) and regenerate; a renderer fix open source can't wait for lands in react/react first, then as a patch to the bundles, which the next sync replaces |
| Exposing new API through a deep path or a new entry point, or removing API without deprecation or because nothing in the repository uses it | Breaks consumers you can't see | A root export in `index.js.flow` (`unstable_` until committed to); internals that frameworks already use go through `unstable-internals-do-not-use` or `react-private-interface`; staged removal (§12) |
| Inventing an API where a web standard serves the same use case and suits React Native's model | Two APIs to learn, and no code sharing with the web | The spec's subset, with deviations documented and tested (§10) |
| A behavior change that is risky at scale without a flag, or a flag used as app configuration | No staged rollout or kill switch at scale; flags are process-global and freeze at first read | A common flag per revertible change, whose default is today's behavior (§11); a real API for anything apps should set |
| Testing runtime JS against Jest mocks, or a flag-gated change at one flag value | Mocks hide the integration bugs that matter, and Fantom runs each flag's `defaultValue`, not what open source ships | A Fantom test through the public API, with `@fantom_flags name:*` (`references/testing.md`) |

## Active seams

Landed mechanisms that are gated, experimental, legacy or being removed at the pin, and that matter beyond their own area. They are not the core of React Native, but a change in one of their areas builds on the mechanism the area is converging on. This table is the only home for their status; each reference's own Status table covers the rest of its area. "Open source" means an app on the default entry points, which pick the stable release level; Meta's apps, Fantom and hosts with their own provider start from `defaultValue` (§11).

| Mechanism | Described in `references/` | Status |
|---|---|---|
| Legacy architecture: the bridge, the legacy `UIManager` and module registry, `RuntimeScheduler_Legacy`, and the bridge's C++ in `ReactCommon/cxxreact` | `change-management.md`, `runtime.md`, `event-loop.md`, `android.md`, `apple.md`, `build.md` | Being removed. Not selectable since 0.82. iOS: most of it is deleted, and `RCT_REMOVE_LEGACY_ARCH`, on by default and always on in the prebuilt core and `Package.swift`, compiles out most of the rest. Android: `@LegacyArchitecture` classes are stubbed and deleted in stages; the bridge's C++ still compiles, and `ReactInstanceManager`'s constructor throws. |
| Module and component interop layers, which run legacy native modules and view managers | `native-modules.md`, `components.md`, `android.md`, `apple.md`, `build.md` | Legacy, on in open source. View managers: `useFabricInterop` (`true`, purpose `operational`, expected `false`) on both platforms, plus `RCTFabricInteropLayerEnabled()` on iOS. Modules: `RCTEnableTurboModuleInterop`, set by `RCTRootViewFactory`, on iOS; `useTurboModuleInterop` (`false`, stage `canary`, purpose `experimentation`, expected `true`, forced on by the OSS stable provider) on Android. iOS can compile both layers out (`RCT_REMOVE_LEGACY_MODULE_INTEROP`, `RCT_REMOVE_LEGACY_COMPONENT_INTEROP`, off by default); Android can't: `UNSTABLE_REMOVE_LEGACY_COMPONENT_INTEROP` is fixed `false` in ReactAndroid's build, and no Android build defines the module macro. When the layers go is unsettled (`references/evolution.md`). |
| Native view configs, read from the platform at runtime instead of generated from a spec | `codegen.md`, `components.md`, `android.md` | Legacy, on in open source: `useNativeViewConfigsInBridgelessMode` (`false`, stage `canary`, purpose `experimentation`, expected `true`) is forced on by both platforms' OSS stable providers. |
| Raw runtime access: `getJavaScriptContext`, Android's `JavaScriptContextHolder`, the runtime behind `RCTBridgeProxy` | `runtime.md`, `android.md`, `apple.md` | Legacy and ungated. |
| Commit branching: React commits on their own revision, merged at the end of the tick | `fabric.md`, `event-loop.md`, `animation.md` | Gated: `enableFabricCommitBranching` and `enableFabricCommitBranchingMergeOnMainThread` (`false`, stage `none`, purpose `release`). |
| Runtime shadow node reference updates at commit time, on every committing thread | `fabric.md`, `animation.md` | Experimental: `updateRuntimeShadowNodeReferencesOnCommit` and `updateRuntimeShadowNodeReferencesOnCommitThread` (`false`, stage `none`). By default, React Native's clones re-point React's handles only when they are made on the JS thread. |
| React's persistent clone protocol: children passed with the clone instead of appended one by one | `fabric.md`, `layout-text.md` | Gated in React, which React Native can't flip: `passChildrenWhenCloningPersistedNodes` is off in React's open-source builds, so the synced renderer clones each changed ancestor empty and appends its children again. |
| Synchronous events, rendered on the UI thread by borrowing the runtime | `events.md`, `event-loop.md` | Experimental: opt-in per event (`experimental_flushSync` in C++, `experimental_isSynchronous` on Android). |
| Web APIs not yet in stable: imperative `EventTarget` methods on element and text nodes, `IntersectionObserver`, `ResizeObserver`, `MutationObserver`, `unstable_flushSync` | `web-apis.md`, `events.md`, `event-loop.md` | Gated, all `false` with purpose `release`: `enableImperativeEvents`, `enableIntersectionObserverByDefault` and `enableResizeObserverByDefault` at stage `canary` (on in the canary and experimental levels), `enableMutationObserverByDefault` and `enableFlushSync` at stage `none`. |
| Android props across JNI: accumulated raw props (Props 1.5) and typed C++ prop diffs (Props 2.0) instead of the JS payload since the node's last commit (Props 1.0) | `components.md`, `mounting.md` | Experimental: `enableAccumulatedUpdatesInRawPropsAndroid`, and `enablePropsUpdateReconciliationAndroid` with `enableExclusivePropsUpdateAndroid` (all `false`, stage `none`). |
| C++ Animated and the shared animation backend | `animation.md`, `layout-text.md` | C++ Native Animated is the default (`cxxNativeAnimatedEnabled`, `true`, stage `stable`), and the platform drivers are legacy. The backend (`useSharedAnimatedBackend`, with `optimizedAnimatedPropUpdates`) is `false` at stage `canary`, but both platforms' OSS stable providers turn it on: open source runs the backend, while Fantom and any host whose provider doesn't turn it on run the legacy prop path through `UIManager::updateShadowTree`. |
| `setNativeProps`, and JS-driven Animated, which commits through it every frame | `animation.md`, `fabric.md` | Legacy: `setNativeProps_DEPRECATED` (`shouldUseSetNativePropsInFabric`, JS-only, `true`). |
| Deep imports and `Libraries/` | `public-api.md` | Being removed. `react-native/Libraries/*` paths still resolve and warn in development, and `react-native/src/*` is gone from `exports` (except Meta's `src/fb_internal/*`); the Strict TypeScript API (default since 0.87) types only the package root. `InitializeCore` is legacy, replaced by `react-native/setup-env`. |
| C++ API tiers: guard headers that mark each header public, for frameworks or private | `public-api.md`, `build.md` | Gated: inert unless a build arms them (`RN_STRICT_API=1` for CocoaPods and SwiftPM, `strictCxxApiEnabled` for Gradle). Apps don't; RNTester and HelloWorld do on both platforms, and so do CI's Android template build and its SwiftPM builds. |
| iOS distribution: the prebuilt `React.xcframework`, the CocoaPods source build, SwiftPM | `build.md`, `apple.md` | The prebuilt core is the default (`RCT_USE_PREBUILT_RNCORE`) and freezes every compile-time choice. Building core from the podspecs is an opt-out and the automatic fallback for a version with no published binary, which includes `main`; no CI lane compiles it. CocoaPods is the default with a deprecation notice; SwiftPM is experimental. |

## Reference files

Load these when the work goes deep on a subsystem:

- `references/runtime.md` — hosts and instances on iOS, Android and `ReactCxxPlatform`, JSI and Hermes, the thread model, executors and `CallInvoker`, `ContextContainer`, startup, errors and teardown.
- `references/event-loop.md` — `RuntimeScheduler`, priorities and yielding, microtasks, the "update the rendering" steps, synchronous access, timers.
- `references/fabric.md` — shadow nodes and families, props and State, the commit, commit and mount hooks, runtime reference updates, the React host config and `UIManagerBinding`, revisions and consistency, surfaces and the `Scheduler`.
- `references/mounting.md` — `MountingCoordinator`, the differ and view flattening, `StubViewTree`, how iOS and Android pull and apply, mounting overrides, view recycling.
- `references/events.md` — emitters, the event queue and beats, categories and priorities, coalescing, the responder system and `EventTarget` dispatch, touch and pointer events.
- `references/native-modules.md` — TurboModule lookup and lifecycle, the Objective-C, Java and C++ bindings and their threads, `react/bridging` and JS value holders, the module interop, device events, platform state modules (dimensions, app state, keyboard, back button).
- `references/codegen.md` — parsers, the schema, generators, how builds run codegen, static view configs, the compatibility check.
- `references/components.md` — component descriptors, props parsing and its cost, view configs, component views and view managers, registration, the view interop, native CSS parsing, the checklists for adding and removing a prop.
- `references/layout-text.md` — Yoga inside the commit, dirtiness, errata and conformance, text measurement and drawing, text caches.
- `references/animation.md` — Animated and its native driver, C++ Animated, the animation backend, `LayoutAnimation`, `setNativeProps`, synchronous prop updates, View Transitions.
- `references/web-apis.md` — DOM nodes, the observers, Web Performance APIs and the clock, web globals, networking and binary data (`fetch`, `XMLHttpRequest`, `Blob`, `FileReader`, `WebSocket`).
- `references/devtools.md` — `jsinspector-modern`, CDP targets, agents and sessions, the inspector proxy and `dev-middleware`, tracing (DevTools and system traces), network inspection, React DevTools, the dev server contract.
- `references/public-api.md` — entry points and exports, deep imports, generated TypeScript types, API snapshots, stability naming, deprecation, `setup-env`.
- `references/build.md` — npm and Maven artifacts, prebuilt binaries, CocoaPods, SwiftPM, the Gradle plugin, CMake and prefab, centrally owned build settings, Hermes distribution, the Metro and Babel defaults and transform profiles.
- `references/android.md` — ReactAndroid's integration, threads, `ReactContext`, packages, fbjni hybrids, Kotlin and Java compatibility, legacy stubs.
- `references/apple.md` — the iOS factory and delegates, `RCTHost` and `RCTInstance`, main-thread rules, Swift interop, legacy removal on iOS.
- `references/testing.md` — the test tiers, Fantom's architecture and APIs, C++ and platform tests, CI.
- `references/change-management.md` — feature flags and their lifecycle, release levels, staged rollout and removal, how changes land, skew between JS and native and between repositories, the seams out-of-tree platforms build on.
- `references/evolution.md` — the original bridge and its problems, what each New Architecture piece was for, the timeline, stated principles and their tradeoffs, where the code breaks its own rules, stated intent with no code, and sources that disagree with the code.

Also authoritative: the repository root's `AGENTS.md`, `__docs__/README.md` and `__docs__/GUIDELINES.md`, the `__docs__` directories beside the code, and reactnative.dev's architecture pages (which lag the code). When the code and this skill disagree, **the code wins** — check the file, then fix the skill.

## Maintaining this skill

Rules for keeping this honest, which must survive any future update:

- **The pinned hash must be public**: a commit on `main` in `react/react-native` that resolves in a fresh clone, never a local, unlanded or work-in-progress one.
- **Describe only landed code.** Unlanded PRs, their review threads and stated plans with no code are not mechanisms; plans go in `references/evolution.md` as stated intent, with their source.
- **Give each fact one home.** State a mechanism in the reference that owns it and link to it from elsewhere; restating it is how one commit makes six passages wrong. A mechanism's status (its gate, default, release stage and expected value) lives in [Active seams](#active-seams) if it is listed there, and otherwise only in its reference's Status table; prose may name a gate but doesn't restate its default.
- **Use the status words the same way everywhere.** *Default*: what an open-source app on the default entry points runs. *Gated*: complete but off in open source, behind a `release` or `operational` flag, a build switch, or a host, library or component option that defaults to off. *Experimental*: off in open source and still being evaluated, behind an `experimentation` flag or an opt-in `experimental_` or `unstable_` API, or partly landed with no gate. *Legacy*: shipped and supported, but closed to new work. *Being removed*: deprecated with its removal stated in code or a commit, and deletion under way or no callers left in the repository. *Removed*: gone at the pin.
- **Weigh by importance, not recency.** A refresh fixes what's wrong and records each new mechanism once, in the reference that owns it. Don't promote a mechanism into this file's description, diagram, principles, checklist or anti-patterns unless it is on by default and load-bearing for typical changes; a gated or experimental one gets a row in a Status table and, if it matters beyond its area, in the table above. Keep PR numbers and benchmark figures out of this file. In references, cite code for code facts, and a commit or PR only for reasoning that lives nowhere in the code.
- **A fix earns text only if it changes a contract.** A run of fixes in one area is how a reference fills with edge cases that the code and its tests already pin. Record the rule a reader must respect, not each case that motivated it, and before finishing a refresh, compare each section's length with the importance of what it covers.
- **Flags move.** Every flag named in the skill must match `ReactNativeFeatureFlags.config.js` and the OSS release-level providers at the pin: re-read each one's `defaultValue`, `ossReleaseStage`, `metadata.purpose` and `metadata.expectedReleaseValue`, and the hand-written stable providers (`ReactCommon/react/featureflags/ReactNativeFeatureFlagsOverridesOSSStable.h`; on Android, `ReactNativeFeatureFlagsOverrides_RNOSS_Stable_Android.kt` and its parent `ReactNativeNewArchitectureFeatureFlagsDefaults.kt`). A deleted flag means its old path is gone: remove it from the Status tables and rewrite the prose that named it. Every flag in the config has a home: a Status row in the reference that owns its area, or a line in that table's preamble saying why not (test-only flags); a cluster of flags with no home means a missing reference.
- **To find what may have drifted**, list the commits since the pin; nearly all of them touch something cited here. Git, with `<remote>` tracking react/react-native (`origin` in a plain clone, `upstream` in a fork): `git log --oneline 64af2293efd2..<remote>/main -- packages private scripts .github`. Sapling: `sl log -r "64af2293efd2::remote/main - 64af2293efd2"`. Then diff `packages/react-native/scripts/featureflags/ReactNativeFeatureFlags.config.js` and the hand-written stable providers on their own.
- **When you refresh the pin**, re-verify the quoted comments and every path (not just the ones you touched), update both dates, re-check every row of every Status table and of the table above, and re-run the flag check.
