# Fabric core: shadow trees, render and commit

This reference covers the shadow tree and how it changes: nodes, families, props and State; the commit and its hooks; runtime shadow node reference updates (RSNRU); React's host config and `UIManagerBinding`; surfaces and `Scheduler`; revisions and the consistency manager; and commit branching. Paths are relative to `packages/react-native/`, and `renderer/` abbreviates `ReactCommon/react/renderer/`; React's files are in react/react, under `packages/react-native-renderer/src/` and `packages/react-reconciler/src/`. Neighbors: mounting and the differ are `mounting.md`; `EventQueue` and `EventBeat`, `events.md`; descriptors and props parsing, `components.md`; Yoga, `layout-text.md`; animation and `setNativeProps`, `animation.md`; the tick, `event-loop.md`; DOM and observers, `web-apis.md`; threads, `runtime.md`.

Fabric keeps **one persistent, immutable shadow tree per surface, advanced by atomic commits**: each commit's revision shares every unchanged subtree, by pointer, with the one before. React produces most revisions; native code commits too, from any thread. Layout runs inside the commit, every stage hands the next an immutable value, and mounting never feeds back into the tree. Four ideas explain most of the code: a node is a value, mutable only until committed; a family, not a node, is an instance's identity; a commit is an optimistic transaction that can re-run; and React owns structure and props, so a native change survives a React render only through State, a commit hook or a runtime reference update.

## The pipeline

```
React render phase (JS thread)                     Libraries/Renderer/implementations/ReactFabric-*.js
  createInstance / cloneInstance / appendInitialChild   (host config: ReactFiberConfigFabric.js in react/react)
        │  nativeFabricUIManager.createNode / cloneNodeWith* / appendChild    renderer/uimanager/UIManagerBinding.cpp
        ▼
UIManager::createNode / cloneNode / appendChild     renderer/uimanager/UIManager.cpp  (new, unsealed nodes)
        │  React commit phase: completeRoot(rootTag, childSet)
        ▼
UIManager::completeSurface ──► ShadowTree::commit   renderer/mounting/ShadowTree.cpp
   tryCommit: transaction(oldRoot) → progressState → commit hooks → layoutIfNeeded
              → [unique lock] revision check · updateMountedFlag · sealRecursive · install
              → shadowTreeDidCommit hooks → mount()
        │  MountingCoordinator::push + shadowTreeDidFinishTransaction(coordinator, mountSynchronously)
        ▼
Scheduler::uiManagerDidFinishTransaction            renderer/scheduler/Scheduler.cpp
   mountSynchronously ? schedulerShouldRenderTransactions now
                      : RuntimeScheduler::scheduleRenderingUpdate → end of the current tick
        ▼
platform pulls MountingCoordinator::pullTransaction → diff → host views          (mounting.md)

Native producers commit into the same ShadowTree, from any thread:
  UIManager::updateState (State) · AnimationBackend · SurfaceHandler::constraintLayout
  UIManager::setNativeProps_DEPRECATED · UIManager::updateShadowTree · ShadowTree::commitEmptyTree (stop, hide)
```

**Data flows one way**: structure and props go from React to C++, and only State, events and runtime references come back.

## Shadow nodes — `renderer/core/ShadowNode.h`

### Anatomy and cloning

`ShadowNode` holds `props_`, `children_` (a shared, const vector), `state_`, `orderIndex_`, `traits_` and `family_`, plus an atomic mounted flag and a weak runtime reference (RSNRU). It is created from a `ShadowNodeFragment` and a family, or cloned from a source node and a fragment, which can't change the tag, surface id or event emitter. A fragment holds references, not owners; its placeholders mean "keep the source's value".

A non-root clone goes through the descriptor (`ConcreteComponentDescriptor::cloneShadowNode`): the clone constructor, `completeClone`, the runtime reference transfer and `adopt`. Root clones built with `RootShadowNode`'s constructor (in `completeSurface`, `commitEmptyTree`, the branch merge and `ViewTransitionModule`) run only that constructor. A clone shares its source's props, children and state unless the fragment replaces them, taking the source node's state rather than the family's newest, since "any clone reading the most recent state might miss state changes done within the commit" (96939f160b1). When the fragment keeps the props, `ShadowNode::clone` re-applies the family's `setNativeProps` values unless the props already include them.

`cloneTree(family, callback)` clones the path from this node to the family's node (`nullptr` if it isn't beneath); `cloneMultiple(families, callback)` clones the union of several paths, each ancestor once; it finds the paths through each family's parent pointer, not the tree, so a family React removed still has its former ancestors cloned, where `cloneTree` returns `nullptr`. Call them on the root a transaction or hook was handed.

### Sealing: mutable until committed, frozen after

`Sealable` (`renderer/core/Sealable.h`) exists because objects are "semi-immutable even if they are explicitly marked as `const`": the immutability rests on logic split between native and JS, so it is checked at run time. A node is mutable until the commit that installs it, where `tryCommit` calls `sealRecursive()` just before installing. Mutators (`appendChild`, `replaceChild`, `setStateData`, the Yoga setters, `setLayoutMetrics` on change) call `ensureUnsealed()`, which only debug builds (`REACT_NATIVE_DEBUG`) check, as "no business logic relies on that" (5d0b51b1077). The family's State, native props and mounted flag, the node's mounted flag and runtime reference, and Yoga's ownership bookkeeping stay mutable by design. Only the producer that created an unsealed node mutates it, on its own thread: React's render (`appendChild`, through the `const_cast` in `ConcreteComponentDescriptor::appendChild`), a transaction or hook building its tree, or layout inside the commit.

**Design rule:** Never mutate a node that a committed revision can reach, through `const_cast` or otherwise: clone it, rebuild the path to the root and commit. Exercise any mutation in a debug build, since release builds don't check, and never branch on `getSealed()`, which release builds hard-wire to `true`.

### Structural sharing

Revisions share unchanged subtrees by pointer, and children lists are copy-on-write (`ShadowNodeTraits::ChildrenAreShared`). A thread that holds a revision (one acquisition of the revision lock, `ShadowTree::getCurrentRevision`) reads the whole tree without locks; React builds and discards work-in-progress trees while others commit; and pointer equality means "unchanged subtree", which `progressState`, `updateMountedFlag` and the differ use to skip work. The costs: every change clones the path to the root, each ancestor copying its children vector and Yoga node; layout caches live on nodes, so a clone of a stale node starts cold (RSNRU, below); and a revision lives while anything holds it, from the mounting coordinator's base revision to JS wrappers awaiting GC.

## Families and identity — `renderer/core/ShadowNodeFamily.h`

`ComponentDescriptor::createFamily` makes one `ShadowNodeFamily` per component instance at `createNode`, and every clone shares it. It holds the tag, surface id, `InstanceHandle` (a `jsi::WeakObject` to React's fiber), `EventEmitter`, descriptor, newest `State` (behind a mutex), parent family (weakly), `nativeProps_DEPRECATED`, and a flag meaning the family "was ever part of a committed shadow tree"; in the mounted flags "mounted" means committed, while mount hooks and `mountSynchronously` mean the platform.

A family lives while anything owns it: its nodes, JS (it is a `jsi::NativeState`, and the observer modules hand families to JS as tokens), and C++ registries such as the animation backend's. `State` and each child's parent pointer hold it weakly. `setParent` keeps the first parent and, in debug builds, asserts if a different live one appears, because React never moves a host instance to another parent, and `getAncestors` depends on that. `getAncestors(ancestor)` walks parent families up, then descends scanning each level's children, so it costs depth × siblings despite its comment's `O(ln(n))`.

| Identity | Names | Origin | Use it for |
|---|---|---|---|
| `ShadowNode` pointer | one revision of one node | every create or clone | "unchanged subtree" checks between trees; never a long-lived key |
| `ShadowNodeFamily` | one host instance, across revisions | `createFamily` at `createNode` | C++ registries, observers, State |
| `Tag` | the family, as an integer | React's `allocateTag` (even, from 2); root tags from `getNextRootViewTag` (11, 21, …) | mounting, JS (`nativeTag`), view commands |

**Design rule:** Key long-lived C++ references on the family, never on a node pointer or a retained node, and resolve the family's node in the revision you mean (`getAncestors` on that revision's root, which JS-facing reads take from `ShadowTreeRevisionProvider`, or `UIManager::getNewestCloneOfShadowNode`). A retained node goes stale once a commit clones it, and keeps its old subtree alive.

## Props and State

**Props** are immutable values built from a source and a delta (`ComponentDescriptor::cloneProps`), sealed with their node. React sends a full payload on create and a diff on clone, both computed by `Libraries/ReactNative/ReactFabricPublicInstance/ReactNativeAttributePayload.js`; parsing is `components.md`.

**State** is "an escape path from unidirectional data flow" (802534e6115): input to the tree from the native side, such as a modal's screen size or an uncontrolled `TextInput`'s text. `State` objects (`renderer/core/State.h`) are immutable and numbered, and the family keeps the newest. `ShadowNodeFamily::setMostRecentState` marks the previous state obsolete and refuses obsolete or repeated ones: trees may commit older nodes, but "we never back out states (they progress linearly)". A state becomes the newest when a node carrying it is committed (`ShadowNode::setMounted(true)` in `updateMountedFlag`) or its family's first node is created.

`ConcreteState::updateState(data or callback, updateMode)` queues the update on the `EventQueue` (`events.md`), replacing the last queued one if it is for the same family. `Asynchronous` updates flush on the JS thread at the next event beat, before its events; `unstable_Immediate` flushes the whole queue, every family's updates included, on the calling thread. Each update is its own commit: `UIManager::updateState` commits a `cloneTree(family)` with a new state, under default options (no reconciliation, immediate mount). The callback can run on any thread, runs again after a conflict, and cancels by returning `nullptr`; an update for a dead family or one no longer in the tree is dropped. Layout also sets state inside the commit (`setStateData` in `ParagraphShadowNode`, `ScrollViewShadowNode`).

**State reconciliation.** React clones the node its fiber holds, whose state can be obsolete, so React commits set `enableStateReconciliation`, and `tryCommit` runs `progressState(newRoot, mainRoot)`: it swaps each obsolete state for the family's newest and clones the path, skipping pointer-identical subtrees and walking whole every child past the first family mismatch. It exists because trees built concurrently by different parties, React and the native state pipeline, don't follow the linear history of commits (afc3c97111c). Native commits skip it.

**Design rule:** Native-owned data that must survive React renders belongs in State, updated through `updateState`; prop values a native driver owns go in a registry that a commit hook re-applies (`AnimationBackendCommitHook`). Never write either into an existing node or expect a plain native props commit to survive the next React commit. Write update callbacks as pure functions of the old data, safe to run several times, and don't count on every queued update applying.

## The commit — `renderer/mounting/ShadowTree.cpp`

One `ShadowTree` per surface, owned by `ShadowTreeRegistry` (keyed by `SurfaceId`, behind a `std::shared_mutex`), holds `currentRevision_` (revision 0 is an empty `RootShadowNode` whose `RootProps` carry the layout constraints and context), the `MountingCoordinator` and the commit mode. `ShadowTree::commit(transaction, options)` takes a function from `const RootShadowNode &oldRoot` to a new root (`nullptr` cancels). `tryCommit`:

1. Reads the base revision, `currentRevision_`, under the shared revision lock.
2. Runs the transaction against the base root, holding no revision lock.
3. If `enableStateReconciliation` is set, runs `progressState` against the base revision.
4. Runs the commit hooks (`shadowTreeWillCommit`); `nullptr` cancels.
5. Lays out: `RootShadowNode::layoutIfNeeded(&affectedLayoutableNodes)`, on the committing thread.
6. Under the unique revision lock: returns `Failed` if the current revision's number changed since step 1; otherwise numbers the new revision one past it, runs `updateMountedFlag(old, new)` under `EventEmitter::DispatchMutex()`, seals and installs.
7. Outside the lock, runs the `shadowTreeDidCommit` hooks with the nodes whose layout changed.
8. In `Normal` commit mode, mounts: `MountingCoordinator::push`, then `shadowTreeDidFinishTransaction(coordinator, mountSynchronously)`. This runs after the lock is released, so racing commits can push out of order; the coordinator keeps the newest (`mounting.md`).

`commit()` retries a `Failed` attempt from step 1, re-running the transaction, reconciliation, hooks and layout, until it succeeds; a debug-only assert fires after 1024 attempts. Optimistic retry can starve a large commit under a stream of small ones, such as UI-thread animation commits racing a React commit. Under `preventShadowTreeCommitExhaustion`, `commit()` makes three optimistic attempts, then a fourth holding a recursive mutex through hooks and mount, and every revision read takes that mutex exclusively.

Each revision carries a `TransactionTelemetry` (`renderer/telemetry/`): `tryCommit` records the commit and layout times and the revision number, and makes it the thread's telemetry during layout so text measurement adds its own time. `MountingCoordinator::pullTransaction` adds the diff; iOS pulls through `TelemetryController`, which adds the mount and hands a per-surface `SurfaceTelemetry` to component views that observe mounting transactions, and Android passes the timings to `FabricUIManager`'s Fabric `ReactMarker`s.

| Option | React (`completeRoot`) | Native default (`{}`) |
|---|---|---|
| `enableStateReconciliation` | true | false |
| `mountSynchronously` | false | true |
| `source` | `React` | `Unknown` |

`AnimationEndSync` marks the animation backend's JS-thread commits that push animated props to React (`animation.md`). What a commit guarantees:

- **Atomic and linear per surface.** A revision is installed whole, numbers rise by one, and each main-branch revision came from a transaction handed its predecessor. Readers see only whole revisions, though mounting can skip those committed between two pulls.
- **No other ordering between producers.** The loser of a race re-runs against the winner's tree, so a transaction that derives its tree from `oldRoot` composes with concurrent commits, and one that ignores it overwrites them.
- **React commits replace the root's children wholesale** (`UIManager::completeSurface` keeps only the root's layout props), so native changes survive only through the channels in "Keeping React and C++ in step".
- **Only React changes structure**, apart from the empty-tree commits that stop or hide a surface: "we can only mutate children from React" (0f2a53d04bb). The exception, under `viewTransitionEnabled`, is `ViewTransitionModule`'s hook, which appends natively created nodes under the root.
- **A commit to a stopped surface is dropped** silently: `UIManager::stopSurface` unregisters the tree first.

**Design rule:** Write a transaction as a pure function of its `oldRootShadowNode`: build the tree inside the lambda (`cloneTree`, `cloneMultiple`), keep side effects out (it can run several times, on any thread), and keep unchanged subtrees pointer-identical. `UIManager::updateShadowTree` and `setNativeProps_DEPRECATED` read the tree before committing; don't copy them. Don't commit structural changes from native code.

**Design rule:** Don't hold a lock across `ShadowTree::commit` that another committer, a hook or `ShadowTreeRegistry::remove` can need. Most commits run inside `ShadowTreeRegistry::visit`, a shared lock that `remove` waits on (`SurfaceHandler` commits under its own link lock instead); hooks run under the hook mutex; `updateMountedFlag` holds the event dispatch mutex and takes each family's mutex. Those registry and hook locks are `std::shared_mutex`es that a thread must not take twice, so never commit, visit the registry or (un)register a hook from a transaction or hook. Don't keep a `ShadowTree &` past `visit`: `UIManager::stopSurface` hands the removed tree to a caller that destroys it. `AnimationBackend::commitUpdates` shows the intended shape: `visit`, then `commit` with a `cloneMultiple` of the root it is handed.

## Commit hooks and mount hooks

`UIManagerCommitHook` (`renderer/uimanager/UIManagerCommitHook.h`) is the "unified way to alter commits" without changing the core (fb4e06b1a5d). Hooks register through `SchedulerToolbox::commitHooks` or `UIManager::registerCommitHook` and are global to the `UIManager`: each runs for every surface and commit source, in registration order, and receives the previous hook's result.

- `shadowTreeWillCommit(tree, oldRoot, newRoot, options)` returns the proposed root, a replacement, or `nullptr` to cancel. It runs after reconciliation and before layout, so a hook needn't trigger layout (8d0b5af1fc1), and it runs on every attempt, on the committing thread, concurrently with other commits to the same tree, under a shared lock that blocks registration; it is `noexcept`. A hook meant for React commits checks `options.source`, as `MutationObserverManager` does. The three-argument overload is for compatibility.
- `shadowTreeDidCommit(tree, root, affectedLayoutableNodes)` runs after install, outside the revision lock and before mounting; `LayoutEventEmitter` (onLayout) and `ResizeObserverManager` share its layout-change signal.
- In-tree commit hooks: `AnimationBackendCommitHook` (re-applies animated props on React, `AnimationEndSync` and merge commits), `MutationObserverManager`, `ResizeObserverManager`, `LayoutEventEmitter` and `ViewTransitionModule`.
- `UIManagerMountHook::shadowTreeDidMount(root, time)` fires with the mounting coordinator's base revision when the platform reports a transaction applied (`Scheduler::reportMount`); `EventPerformanceLogger` and `IntersectionObserverManager` use it.

**Design rule:** A hook returns `newRootShadowNode` untouched when it has nothing to do, and otherwise clones only what it changes, since every commit on every thread pays for it. Concurrent commits read its own state, so publish that state as immutable snapshots, as `AnimatedPropsRegistry::getMap` does, never as a container another thread mutates.

## Layout inside the commit

`RootShadowNode::layoutIfNeeded` lays out the proposed root synchronously on the committing thread, after the hooks and before the revision check, writing into the unsealed new tree and collecting the nodes whose layout changed; `layout-text.md` owns how, and what code inside layout must assume. Constraints and layout context are `RootProps`, so changing them is a commit (`SurfaceHandler::constraintLayout`). Layout stays in the commit so that React's layout effects can read it when `completeRoot` returns; the background executor that once ran React commits off the JS thread was removed for breaking exactly that (RFC 0744).

**Design rule:** A committed revision is always laid out. Don't move layout out of the commit or lay out a tree you won't commit (a throwaway clone, as in `measure`, excepted); route any change to layout inputs through a commit.

## The React side: persistent mode and the binding

React's host config (`ReactFiberConfigFabric.js`) sets `supportsPersistence = true`. Its `Instance` pairs `node`, the JS handle to one revision, with `canonical`, the state all clones share. React creates nodes with `createNode`; clones with `cloneNodeWithNewProps` when only props changed (an empty diff keeps the instance) or `cloneNodeWithNewChildren[AndProps]`; hides Activity and Suspense subtrees with `display: 'none'` clones; and commits with `completeRoot(containerTag, childSet)`.

A cloned child makes every host ancestor clone with new children (`doesRequireClone` in `ReactFiberCompleteWork.js`). Under React's `passChildrenWhenCloningPersistedNodes` (status: SKILL.md, Active seams), the children travel with the clone call; without it the clone starts empty and React re-appends each child with `appendChild`, a JSI call per child that dirties the parent's layout (`renderer/core/__docs__/passChildrenWhenCloning.md`), and collects the root's children with `createChildSet`/`appendChildToSet` ("TODO: remove when passChildrenWhenCloningPersistedNodes is rolled out"). The binding accepts both shapes.

`UIManagerBinding` (`renderer/uimanager/UIManagerBinding.cpp`) is a `jsi::HostObject` that `Scheduler` installs as `global.nativeFabricUIManager` on the JS thread; its JS type is the hand-written `Spec` in `Libraries/ReactNative/FabricUIManager.js`. A JS `Node` carries a `ShadowNodeWrapper` as `jsi::NativeState`, a `shared_ptr<const ShadowNode>` that RSNRU can re-point, so JS owns what it holds: "The shadow node is freed only when the GC collects this object", and `createNode` reports 2 KB of external memory. `completeRoot` calls `UIManager::completeSurface` synchronously with the React options.

A work-in-progress tree is unsealed nodes that only the thread running React references; an abandoned render is freed when the GC collects its wrappers, and C++ learns which tree won only at `completeRoot`, so no C++ API may assume a node from JS is committed. React renders and commits on whichever thread holds the runtime: the JS thread, or one borrowing it synchronously (`event-loop.md`). `Libraries/Renderer/implementations/ReactFabric-*.js` are `@generated` builds synced from react/react; besides `react-native/setup-env`, they import RN only through `react-native/react-private-interface`, "a private contract between `react` and `react-native`" (b7edeb71269).

**Design rule:** Change the host config in react/react and land it with a renderer sync; never edit the generated files. Keep the binding accepting every call shape a supported React build sends, child sets and child-passing clones both, until React's flag rolls out.

## Keeping React and C++ in step

React bases each render on the nodes its fibers hold, not on the mounted revision (`renderer/animationbackend/__docs__/AnimationBackend.md`). A native change between two React commits survives the second only through State and reconciliation; a commit hook re-applying it from a registry; `setNativeProps_DEPRECATED`, whose values the family keeps and merges into later clones; or a runtime reference update, so that React's next clone starts from RN's node.

### Runtime shadow node reference updates (RSNRU) — `renderer/core/__docs__/RSNRU.md`

Each node keeps a weak pointer to the JS wrapper bound to it (`runtimeShadowNodeReference_`). When RN clones a node itself, with the fragment's default `runtimeShadowNodeReference = true`, `ShadowNode::transferRuntimeShadowNodeReference` passes the pointer to the clone and re-points the wrapper, so React's next clone starts from the laid-out, state-progressed node with its layout cache.

Transfer and re-pointing happen at clone time, and only on the thread tagged by `ShadowNode::setUseRuntimeShadowNodeReferenceUpdateOnThread(true)`, the JS thread (`UIManagerBinding::createAndInstallIfNeeded`), because re-pointing from more than one thread corrupts React's fiber tree (2944752a5de). So a clone made on any other thread carries no reference, and the chain breaks there until React clones that node again; and a wrapper can be re-pointed to a clone from an attempt that then fails or is canceled. Two flags (status: SKILL.md, Active seams) instead carry the reference on every thread and re-point only inside `updateMountedFlag`, for installed trees: `updateRuntimeShadowNodeReferencesOnCommit` in React and `AnimationEndSync` commits, during which "no React render will start or is running" (e51a5f0ab87), and `updateRuntimeShadowNodeReferencesOnCommitThread` in any commit on the tagged thread. RSNRU can also hand React a child that the parent it keeps was not laid out with (the `<Activity>` case in `renderer/core/__docs__/passChildrenWhenCloning.md`).

**Design rule:** Clone through `ShadowNode::clone` or `ComponentDescriptor::cloneShadowNode` with the default fragment, so references follow RN's clones, and let only the JS thread, or a React commit, re-point a wrapper; a clone that JS asked for passes `runtimeShadowNodeReference = false`. A clone made off the JS thread leaves React on an older node, so what React needs from it must also arrive through State, a hook or a JS-thread commit (`AnimationBackend::requestAsyncFlushForSurfaces`).

## Reads: lookups and UI consistency

`UIManager::getNewestCloneOfShadowNode(node)` finds the family's node in main's current revision, for `getRelativeLayoutMetrics` (in the binding's spec, with no JS caller in the repository), `findNodeAtPoint` and pointer events, because the node React holds is often not the newest clone (8ca55945494). DOM APIs, `measure*` and ResizeObserver read `ShadowTreeRevisionProvider::getCurrentRevision(surfaceId)` and find the node by family through `ShadowNodeFamily::getAncestors` (`DOM.cpp` wraps it in a file-local `getShadowNodeInRevision`; `ResizeObserver` calls it directly).

`RuntimeScheduler` holds a `ScopedShadowTreeRevisionLock` per tick (`event-loop.md`). Under it, `LazyShadowTreeRevisionConsistencyManager` (`renderer/uimanager/consistency/`) captures a surface's root at the tick's first read, returns it to later reads, and advances it when React commits (`UIManager::completeSurface` calls `updateCurrentRevision`); outside a locked tick it returns the live revision. Any thread can commit, but the design locks "the JS thread into seeing a specific revision" (332355e80ff, after RFC 0607).

**Design rule:** JS-facing reads go through `ShadowTreeRevisionProvider`, since `ShadowTree::getCurrentRevision()` can change mid-task. The newest-clone lookups and `findShadowNodeByTag_DEPRECATED` (behind the tag-based calls in `Libraries/ReactNative/UIManager.js`) read main's live revision; don't copy them.

## From commit to screen

`ShadowTree::mount` pushes the revision and calls `Scheduler::uiManagerDidFinishTransaction`, which first calls the platform's `schedulerDidFinishTransaction`, a no-op except on Android, whose mounting must see every transaction (`mounting.md`). A native commit then calls `schedulerShouldRenderTransactions` at once; a React commit queues the call for the tick's "update the rendering" step, so that layout effects land before paint. `event-loop.md` ("Update the rendering") owns that hand-off and what it means for paint and for native commits made mid-tick.

### Commit branching

Behind `enableFabricCommitBranching` (status: SKILL.md, Active seams), React and `AnimationEndSync` commits land on a separate `currentReactRevision_`, never mounted directly; every other source commits to main. `tryCommit` takes a React-branch commit's base from the pending React revision, if any, which hooks see as `oldRoot`, though reconciliation still runs against main; syncs the root's layout props from main for React and merge commits (`progressRootLayoutInfo`); and installs React-branch commits without the revision check, taking the unique revision lock only to install. Their revisions are numbered main plus one, so two can share a number; compare roots by identity, as `mergeReactRevision` does. `tryCommit` also asserts that a React-branch commit doesn't mount synchronously, yet `AnimationBackend::requestAsyncFlushForSurfaces` commits with source `AnimationEndSync` and leaves `mountSynchronously` at its default, `true`, so with `useSharedAnimatedBackend` also on, that commit fails the assert in debug builds (derived from the code, not reproduced). JS-facing reads prefer the pending React revision. At the end of the tick, `Scheduler` promotes it and asks the platform to merge, and `ShadowTree::mergeReactRevision` commits a root clone of it onto main with reconciliation, `mountSynchronously` and source `ReactRevisionMerge`; the merge skips mounted flags, which the React-branch commit already set. A merge promotes the React revision to main, "losing changes that happened between fork and merge", which their owners must re-apply with a commit hook (45b48174149). Merges run in the tick's rendering step, normally on the JS thread, or on the UI thread under `enableFabricCommitBranchingMergeOnMainThread`. On Android without `enableAccumulatedUpdatesInRawPropsAndroid`, every intermediate React revision is merged in order, because each "carries only the props applied in that specific revision" (bcadedaba45).

**Design rule:** Under branching, a native change committed to main between fork and merge survives the merge only as State, which the merge reconciles, or through a hook that re-applies it on the `ReactRevisionMerge` commit; keep what a native producer owns in State or a hook's registry, never only in main's nodes.

## Surfaces and the Scheduler — `renderer/scheduler/`

`Scheduler` owns the `UIManager`, the `EventDispatcher` (whose state pipe calls `UIManager::updateState`), the component registry and the commit hooks (the toolbox's, plus `LayoutEventEmitter`); creates the shared `AnimationBackend` under `useSharedAnimatedBackend`; installs the binding on the JS thread; and forwards to the platform's `SchedulerDelegate`, which every host implements (`SchedulerDelegateProxy` in `React/Fabric/RCTScheduler.mm`, `FabricUIManagerBinding`, ReactCxxPlatform's `SchedulerDelegateImpl`).

`SurfaceHandler` owns one surface's lifecycle: `Unregistered`, `Registered` (`Scheduler::registerSurface`), `Running`. `start()` creates and registers the `ShadowTree` and runs `RN$AppRegistry.runApplication(moduleName, {rootTag: surfaceId, initialProps, fabric: true}, displayMode)` on the JS thread. `stop()` removes the tree from the registry, which waits for in-flight commits, schedules `RN$stopSurface` on the JS thread, then commits an empty tree to the removed tree so the platform tears down its views. `DisplayMode` maps to `CommitMode`: `Suspended` commits without mounting (pre-rendering), `Hidden` commits an empty tree and re-commits the current one while suspended, and `Visible` (commit mode `Normal`) mounts the current revision. `SurfaceManager`, meant for "the transition period only", serves ReactCxxPlatform's `ReactHost`.

**Design rule:** Stop and unregister every surface before destroying its `SurfaceHandler` or the `Scheduler`, both of which assert it; a `Scheduler` destroyed with live surfaces removes them in a way its destructor admits "in theory, it can deadlock".

## Threads and the cost of an update

| Work | Thread |
|---|---|
| React render (`createNode`, `cloneNode*`, `appendChild`) | the thread holding the runtime: JS, or one borrowing it synchronously |
| React commit: reconciliation, hooks, layout, install | the same thread, inside React's commit phase |
| State update commit | JS at the next event beat (`Asynchronous`), or the caller (`unstable_Immediate`) |
| Other native commits (animations, `constraintLayout`, libraries) | the caller, often the UI thread |
| `shadowTreeDidCommit` hooks (onLayout emission) | the committing thread |
| Mount notification for a React commit; branch merge | the end of the tick (`RuntimeScheduler_Modern::updateRendering`), on the thread running it (normally JS), unless the merge is moved to the UI thread |

Without `passChildrenWhenCloningPersistedNodes`, a React update to one leaf's props costs one `cloneNodeWithNewProps` (a props parse), then per host ancestor a `cloneNodeWithNewChildren` plus an `appendChild` per child, so JSI calls grow with the siblings along the path and each ancestor's layout is dirtied; Yoga re-lays out that path while unchanged siblings hit their caches. Each queued state update costs `getAncestors`, a clone per ancestor, layout and an immediate mount. A retry re-runs the transaction, reconciliation, hooks and layout, but not React's JSI calls.

**Design rule:** Keep work proportional to the change: keep unchanged subtrees pointer-identical, don't clone in a hook or transaction when nothing changed, batch a native update to many nodes into one `cloneMultiple` transaction, and keep per-node work out of the commit's loops, which run for every node on the path in every attempt.

## Testing and diagnostics

C++ tests are in `renderer/core/tests`, `renderer/mounting/tests` (`StateReconciliationTest`, `ShadowTreeReactBranchingTest`, `ShadowTreeLifeCycleTest`) and `renderer/uimanager/tests`, run in OSS CI by `./gradlew :private:react-native-fantom:testReactCommon`. Fantom tests (`src/private/renderer/*/__tests__/*-itest.js`, `Libraries/ReactNative/__tests__/*-itest.js`) cover React through mount; `@fantom_flags enableFabricCommitBranching:*` runs both values, and `FantomForcedCloneCommitHook` forces native clones (`testing.md`). Test commit or reconciliation changes with commits from more than one source: a lone React commit never retries and finds no obsolete state. In debug builds, `LeakChecker` (`renderer/leakchecker/`) logs families of the previously stopped surface that survive a forced GC.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Locking a commit after three failed attempts | experimental | `preventShadowTreeCommitExhaustion`: off (stage `experimental`); on at the OSS Experimental level, iOS and Android |
| Seal checks, `LeakChecker` | default | `REACT_NATIVE_DEBUG`: debug builds only |
| `findShadowNodeByTag_DEPRECATED`, the three-argument `shadowTreeWillCommit`, `SurfaceManager`, `onUnmountedFamilyDestroyed` | legacy | none; the last is `[[deprecated]]` in favor of `onFamilyDestroyed`, with no callers outside its test |
| `ShadowNode`'s `*ListOf*` aliases | being removed | `[[deprecated]]`; `9cff12c1e18` replaced every use and says they "will be deleted later" |
| Background executor (React commits off the JS thread) | removed | none |
| Legacy (non-concurrent) React roots | removed | none |

## Direction

- **Web event-loop semantics for paint and reads.** React commits paint only at "update the rendering", JS reads one revision per tick, and commit branching closes the case where a native commit mounts an intermediate React revision. Build host-facing work on `scheduleRenderingUpdate` and JS reads on `ShadowTreeRevisionProvider`.
- **React's tree as the base, with explicit channels back.** RSNRU keeps React on RN's clones, and features leave the core for hooks: onLayout moved out of `ShadowTree` into a `shadowTreeDidCommit` hook (55195ca43fe), and a hook re-applies animated props. Build on State, hooks with registries, and default clones.
- **Commits from any thread**: the exhaustion lock, commit-time RSNRU, and UI-thread animation commits whose hook reads immutable snapshots. Build on pure transactions, `cloneMultiple` and hooks with immutable state.
- **A cheaper React-to-C++ protocol**: passing children when cloning keeps unchanged parents clean and retires the child-set calls.
- **Fewer legacy paths, a tiered C++ API.** Headers carry API tiers (`renderer/core` public; `ShadowTree`, `UIManager`, `Scheduler`, `SurfaceHandler` and the hook interfaces for frameworks; internals private), enforced under `RN_STRICT_API` (`public-api.md`). Extend Fabric through the frameworks tier, never through the legacy entry points listed in Status.
