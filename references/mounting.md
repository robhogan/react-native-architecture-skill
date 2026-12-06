# Mounting: diffing, flattening and platform mounting

This reference covers how a committed revision becomes host views: the mutation script and `StubViewTree`, the differentiator and view flattening, `MountingCoordinator` and its override delegates, when each host pulls and which thread pays for the diff, and the iOS and Android mounting layers, view recycling included. Paths are relative to `packages/react-native/`: `renderer/` abbreviates `ReactCommon/react/renderer/`, `java/` abbreviates `ReactAndroid/src/main/java/com/facebook/react/` and `jni/` abbreviates `ReactAndroid/src/main/jni/react/`. The commit, mount hooks and surfaces are `fabric.md`; "update the rendering" is `event-loop.md`; component views, `ViewManager`s and props parsing are `components.md`; LayoutAnimation, C++ Animated and direct prop writes are `animation.md`; event emitters are `events.md`; Fantom is `testing.md`.

The central idea: **the platform never walks the shadow tree.** It receives a script of five mutation kinds, computed in shared C++ by diffing two immutable revisions (the one it was last given and the newest committed one), with view flattening folded into the diff. Platform mounting layers interpret that script. They differ in when they pull it, which decides the thread that diffs, and in how props cross into the platform: typed C++ objects on iOS, maps over JNI on Android.

```
ShadowTree::commit ─► ShadowTree::mount                               renderer/mounting/ShadowTree.cpp
   MountingCoordinator::push(revision)         keeps only the newest pending revision
   Scheduler::uiManagerDidFinishTransaction                           renderer/scheduler/Scheduler.cpp
      ├─ SchedulerDelegate::schedulerDidFinishTransaction   every commit (Android's per-commit model pulls here)
      └─ mountSynchronously ? now : RuntimeScheduler::scheduleRenderingUpdate ("update the rendering")
            └─ SchedulerDelegate::schedulerShouldRenderTransactions
                 iOS       RCTSurfacePresenter ─► RCTMountingManager scheduleTransaction: ─► main queue
                 Android   FabricUIManagerBinding ─► FabricMountingManager::executeMount ─► IntBufferBatchMountItem
                           ─► MountItemDispatcher (DISPATCH_UI frame, or inline on UI) ─► SurfaceMountingManager
                 C++ host  SchedulerDelegateImpl ─► IMountingManager::executeMount
pull:  MountingCoordinator::pullTransaction      under the coordinator's mutex, on the pulling thread
          calculateShadowViewMutations(base, latest)                  renderer/mounting/Differentiator.cpp
          ─► MountingOverrideDelegate chain (LayoutAnimation, C++ Animated, View Transitions)
          ─► MountingTransaction {surfaceId, number, mutations, telemetry}; latest becomes the base
apply on the main/UI thread ─► reportMount (posted) ─► UIManagerMountHook::shadowTreeDidMount
```

## The mutation script

`ShadowView` (`renderer/mounting/ShadowView.h`) is the platform-facing snapshot of one node: `componentName`, `componentHandle`, `surfaceId`, `tag`, `traits`, `props`, `eventEmitter`, `layoutMetrics` and `state`. Its `operator==` compares props, event emitter and state by `shared_ptr` identity and layout metrics by value, and ignores `traits` and `componentHandle`. A `ShadowViewMutation` (`ShadowViewMutation.h`) has one of five types:

| Type | parentTag | oldChildShadowView | newChildShadowView | index |
|---|---|---|---|---|
| Create | `kNoTag` | empty | the view | -1 |
| Delete | `kNoTag` | the view | empty | -1 |
| Insert | host parent | empty | the view | position among the host parent's children |
| Remove | host parent | the view | empty | position among the host parent's children |
| Update | current host parent (`0` for the root) | before | after | -1 |

A mutation list is a **script**: each mutation is valid against the host tree the previous one left. `StubViewTree::mutate` (`renderer/mounting/stubs/StubViewTree.cpp`) is its executable specification. Fantom's tester mounts into one, and a build that defines `RN_SHADOW_TREE_INTROSPECTION` (`renderer/debug/flags.h`) replays every transaction into one and, unless an override delegate rewrote it, compares the result with a tree built without the differ.

What a mounting layer may assume:

- **Lifecycle per tag:** Create → Insert → (Update | Remove → Insert)* → Remove → Delete, where a Remove → Insert pair is a move. Create never names a live tag and Delete only a live one; an Insert's child exists and is detached, with `0 <= index <= childCount`; a Remove names the child at exactly `index` of `parentTag`; an Update's tag exists and, when `parentTag != 0`, is a child of `parentTag`.
- **Indices count host views only**, in paint order (slicing, below), not React children.
- **Order within a host level:** subtree teardown, then Updates, Removes (highest index first), Deletes, Creates, the remaining descendant mutations and Inserts (lowest index first), per `OrderedMutationInstructionContainer`. So an Update precedes the Remove of the same view and names the old parent. New subtrees are usually assembled before their root is inserted, and removed subtrees torn down before their root is removed, but the (un)flattening paths break both orders (`Mounting-itest.js`): rely on sequential validity and nothing stronger.
- **React never reparents.** "It is currently not possible for ReactJS, and therefore React Native, to move a node *from* one parent to another without an entirely new subtree being created" (`calculateShadowViewMutationsFlattener`). A view changes host parent only when an ancestor is flattened or unflattened, as a Remove and an Insert of the same tag with no Delete or Create.
- **A tag can die and come back.** A family keeps its tag, so a `<View>` that stops forming a host view is Deleted and, when it forms one again, Created under the same tag.
- **A transaction can span many commits**, so intermediate revisions never reach the platform, except under Android's per-commit model, which concatenates each commit's list per surface (`MountingTransaction::mergeWith`): each intermediate state is applied within one batch, unpainted, and one batch can Delete and then Create the same tag.
- **The root** (tag equal to the surface id) is only ever Updated, with `parentTag` 0; each platform creates its root view when the surface attaches.

What the platform must guarantee in return:

- **Apply each pulled transaction completely, in pull order, on the main/UI thread, in one turn of its loop.** The pull makes the latest revision the base, so the next diff assumes it is on screen. `MountingCoordinator::pullTransaction` is thread-safe, but "a consumer should always call it on the same thread (e.g. on the main thread) or ensure sequentiality of mount transactions separately."
- **Own the managed child list.** Nothing else inserts, removes or reorders managed children, and subviews a view adds for itself stay out of the indexed list. iOS asserts this (`React/Fabric/Mounting/UIView+ComponentViewProtocol.mm`, `RCTViewComponentView`); Android's `SurfaceMountingManager.removeViewAt` repairs a mismatch and logs a soft exception.
- **One live view per tag per surface**; forget the tag on Delete; detach a view before its Delete (`RCTComponentViewRegistry` asserts "Attempt to recycle a mounted view").
- **Report the mount** (`Scheduler::reportMount`) after applying, so mount hooks run (`fabric.md`). Both platforms post it to a later main-thread turn: "Notify mount when the effects are visible and prevent mount hooks to delay paint."

What it must not assume: that `oldChildShadowView` is on screen. Override delegates rewrite mutations after the diff (so `StubViewTree` checks only its tag), and iOS passes no old props or state on Insert. Components compare against what they last applied.

**Design rule:** A differ change keeps every list valid against `StubViewTree` (the randomized `renderer/mounting/tests/ShadowTreeLifeCycleTest.cpp` and the fixed tests beside it) and keeps the Fantom expectations in `src/private/renderer/mounting/__tests__/Mounting-itest.js` and `Libraries/Components/View/__tests__/View-itest.js`, run across both values of any new flag (`@fantom_flags name:*`). Platform code relies on the assumptions above and nothing stronger.

## The differentiator — `renderer/mounting/Differentiator.cpp`

`calculateShadowViewMutations(oldRoot, newRoot)` asserts that the roots share a family, emits a root Update if the root's `ShadowView` changed, and recurses over **host levels**, not React children. It is a function of two immutable trees and holds no state between pulls, which is what lets it diff any older revision against any newer one.

- **Identity pruning.** A matched pair recurses into its children only if the `ShadowNode` pointers differ (or, with culling, its culling context changed). Structural sharing makes the work proportional to the changed paths, times the children of each changed node, which are sliced in full in both revisions.
- **Per level:** stage 1 walks the common prefix of pairs with equal tags and unchanged flattening and concreteness, emitting Updates; if one list runs out, the rest are all removals or all insertions; otherwise a greedy two-pointer pass emits moves as Remove plus Insert and defers Deletes and Creates to the end of the level, the Deletes "to make sure that a node was not reparented into an unflattened node that occurs *after* it in the hierarchy, due to zIndex ordering". Greedy matching makes moving the first of n children to the end cost n−1 Removes and n−1 Inserts (`Mounting-itest.js`, "worst case for greedy").
- **Ownership.** Every `ShadowViewNodePair` of a call lives in a `ViewNodePairScope`, a `std::deque`, so vectors and maps hold stable raw pointers to it.
- **Flattening transitions.** When a matched node's flattening changes, `calculateShadowViewMutationsFlattener` moves its children between the node and its host parent, recursing through nested flatten and unflatten cases and emitting Updates against the parent each view is in at that moment (`parentTagForUpdate`). The design keeps every node visible to the differ, marked flattened or not, and Joshua Gross called the result "substantially harder to reason about, harder to read, and harder to understand" (92091b8b316). Differ bugs concentrate here: a wrong `parentTag` on Updates (Android's `UpdateLayout` reads it) and views deleted or re-created by a nested (un)flattening.

**Design rule:** Treat `Differentiator.cpp` as correctness-critical and hard to read. Land behavior changes and optimizations behind a flag, always with a Fantom reproduction that fails without the change (narrow crash fixes have landed unflagged). Prefer reducing the differ's input over restructuring how it emits mutations.

### Slicing a host level — `renderer/mounting/internal/sliceChildShadowNodeViewPairs.cpp`

`sliceChildShadowNodeViewPairs` turns a node's children into the pairs of its host level. It:

- skips `Hidden` nodes (`display: none`) and their subtrees (on Android only under `useTraitHiddenOnAndroid`), and culled nodes when culling is on;
- includes a flattened child itself, marked `flattened`, followed by its hoisted children, whose frames are offset by the origins of the flattened ancestors they were hoisted from (`contextOrigin`): **a host view's frame is relative to its host parent**;
- puts `position: static` children before positioned ones, then stable-sorts by `orderIndex` (a positioned node's zIndex) only when one is non-zero, the CSS 2.1 painting order (Appendix E, linked from the `FormsStackingContext` trait);
- numbers concrete pairs only (`mountIndex`).

So **child order is paint order**. zIndex is resolved here, never with platform z-positions (iOS hit testing relies on it: "lists of `ShadowView`s are already sorted based on `zIndex` prop", `RCTViewComponentView.mm`), though Android's own Z (`elevation`) can still reorder drawing among siblings. `sliceChangedChildShadowNodeViewPairs` (behind `skipUnchangedChildrenInDifferentiator`) leaves out children that are the same node at the same offset in both trees, falling back to full slicing when their structure, flattening or ordering differs or culling is on.

**View culling** (`enableViewCulling`, `renderer/mounting/internal/CullingContext.cpp`) drops children whose overflow frame misses the viewport of the nearest enclosing scroll view, if that one clips. A component with side effects beyond rendering sets `Unstable_uncullableView` (Modal and VirtualView do), which `ShadowNode` propagates to every ancestor as `Unstable_uncullableTrace`, so no node on the path to it is culled; iOS turns culling off while accessibility APIs are in use.

## View flattening

Flattening is decided by traits (`renderer/core/ShadowNodeTraits.h`), and **only `<View>` decides per instance whether it forms a host view**: `ViewShadowNode::initialize` (`renderer/components/view/ViewShadowNode.cpp`) recomputes `FormsView`, `FormsStackingContext` and `ChildrenFormStackingContext` from props on every construction and clone. Every other view-like component inherits `ConcreteViewShadowNode::BaseTraits` (`ViewKind | FormsStackingContext | FormsView`) and always mounts; on Android, `SelectableParagraph`, and `Paragraph` when `enablePreparedTextLayout` is off, drop the stacking context because a `TextView` cannot hold child views. The exception is `display: contents`, which sets `ForceFlattenView` on any Yoga node. Two traits answer two different questions:

- `FormsView`: "the node must form a `ShadowView`", that is, it needs its own host view.
- `FormsStackingContext`: its children mount inside it. "A Stacking Context forms a level of a `ShadowView` hierarchy", named after the CSS concept. For `<View>` it implies `FormsView`.

| Node | Host view? | Its children |
|---|---|---|
| `FormsStackingContext` | yes | mounted inside it |
| `FormsView` only | yes | hoisted into the nearest stacking-context ancestor, after it, offset by its origin |
| neither | no | hoisted |
| `ForceFlattenView` (`display: contents`) | no | hoisted |
| child of a `ChildrenFormStackingContext` parent | yes | mounted inside it |

The `FormsView`-only row surprises platform code: a View with a background whose children are its siblings on the platform. `ChildrenFormStackingContext` comes from `collapsableChildren={false}`, which `ScrollView` sets on its content view when `maintainVisibleContentPosition` (or `snapToAlignment` on Android) needs "the metrics of mounted views for anchoring" (`ScrollView.js`).

**The predicate** (`ViewShadowNode::initialize` is the authority) makes a stacking context of whatever needs its children inside it or changes how they paint: `collapsable={false}`, `nativeID`, `accessible`, any touch, pointer or responder handler, `pointerEvents` `none` or `box-only`, opacity ≠ 1, transforms, filters, blending and isolation, clipping `overflow`, zIndex on a positioned view, `display: none`, `shadowColor`, `removeClippedSubviews`, `cursor`, `onSafeAreaInsetsChange`, and the accessibility props a platform reads from a container. A background color, border widths, `testID`, a box shadow, a background image or an outline form a host view only. `HostPlatformViewTraitsInitializer` adds platform terms: on Android, `elevation` forms a stacking context, and native drawables, focusability, offscreen compositing and hardware textures form a view.

**Why it exists.** Fewer host views means less memory, garbage collection and traversal on the UI thread; the render-pipeline docs report production trees of 600 to 1000 shadow nodes reduced to about 200 host views.

**Where it surprises platform code:**

- A host view's parent is not its React parent, and zIndex is scoped by stacking contexts (CSS semantics), so a positioned child of a flattened parent orders among that parent's siblings.
- Tag lookups find nothing for a flattened View: `findComponentViewWithTag` returns nil on iOS, Android view commands fail with a retryable exception, and native code that resolves views by tag breaks unless the target sets `collapsable={false}`. JS refs still work, because layout and DOM APIs read the shadow tree, and `setNativeProps` commits through it (`animation.md`), so it can unflatten its target.
- `display: none` deletes the subtree's host views on iOS (`Hidden`) but only hides them on Android (`View.INVISIBLE`) unless `useTraitHiddenOnAndroid`. React hides Suspense and Activity content this way (`cloneHiddenInstance`), so on iOS that destroys native view state; scroll views restore their offset from state.
- Toggling a flattening-relevant prop (opacity to 1, a background to transparent) deletes or creates the host view and reparents its children: a cost, a source of lost native state, and under Android's Props 1.0 a source of props that are not resent ("How props reach the view").

**Design rule:** A new `<View>` prop that the platform applies to the host view must enter the predicate, and its author must say which trait: `FormsView` if only the view itself must exist; `FormsStackingContext` if its children's placement, clipping, paint order, hit testing or accessibility grouping depends on being inside it. Pieter De Baets asks exactly this in review (PR #59817): does the prop need a stacking context, which keeps the parent-child structure, or is `formsView` enough? Add `View-itest.js` cases for both "unflattens view" and "does not unflatten view".

## `MountingCoordinator` — `renderer/mounting/MountingCoordinator.cpp`

One per `ShadowTree`, created with its initial revision. Commits happen on any thread and release the commit lock before pushing; the coordinator hands their results to the mounting thread in order, as diffs between whole revisions.

- `push` keeps only the newest pending revision and ignores one older than the base: "Another thread may already have diffed a newer revision … Never recreate removed views by diffing backwards from that newer base."
- `pullTransaction` runs entirely under the coordinator's mutex: if a revision is pending it numbers a transaction, diffs base → latest with telemetry, passes the result through the override delegates and makes the latest revision the base. The diff runs on the pulling thread, a concurrent `push` waits for it, and the old base is released there too unless `enableDestroyShadowTreeRevisionAsync` hands it to a `LowPriorityExecutor`.
- `revoke()` (from `~ShadowTree`) drops both revisions, because the coordinator does not own the `ComponentDescriptor`s its `ShadowNode`s depend on; a later pull diffs nothing.
- `waitForTransaction` blocks the calling thread until a revision is pending; `-[RCTFabricSurface synchronouslyWaitFor:]` is its caller.
- "Mounted" in `updateMountedFlag`, `ShadowNode::setMounted` and `ShadowNodeFamily::hasBeenMounted` means **committed**: "Its view may not have been mounted on the platform yet."

**Override delegates.** `MountingOverrideDelegate` is a chain: each delegate whose `shouldOverridePullTransaction()` is true receives the mutations so far and returns a transaction, which can exist with no new revision. While a LayoutAnimation runs, `UIManager::animationTick` → `ShadowTree::notifyDelegatesOfUpdates` makes the platform pull every frame without a commit. The delegates, all owned by `animation.md`, are `LayoutAnimationKeyFrameManager` (`enableLayoutAnimationsOnIOS`, `enableLayoutAnimationsOnAndroid`), `AnimatedMountingOverrideDelegate` (only with `useSharedAnimatedBackend` off) and `ViewTransitionModule` (`viewTransitionEnabled`). The shared animation backend uses none: it commits layout props with `mountSynchronously` and writes other props straight to views.

**Design rule:** Structure (Create, Delete, Insert, Remove) reaches the platform only as a valid mutation script, from a commit or a `MountingOverrideDelegate`. The tag-addressed side channels of `SchedulerDelegate` (view commands, accessibility events, the JS responder, direct prop writes, view snapshots) never change structure. A new side channel must handle a tag with no view (flattened, culled, deleted or not yet created), and one that writes props must survive later commits through a reconciliation mechanism, as the animation backend's commit hook does (`animation.md`).

## When transactions are pulled, and where the diff runs

`Scheduler` calls `schedulerDidFinishTransaction` on every commit, and `schedulerShouldRenderTransactions` either at once or, for React's commits (`mountSynchronously = false`), in "update the rendering" (`fabric.md`, `event-loop.md`). Each host uses the two calls differently:

| | iOS | Android per-commit model |
|---|---|---|
| `schedulerDidFinishTransaction` | nothing | pulls; appends to the surface's pending transaction (`mergeWith`) |
| `schedulerShouldRenderTransactions` | `scheduleTransaction:`: inline on main, else `dispatch_async` to main | `executeMount` for each pending transaction; queues the batch |
| Thread that diffs | main | each committing thread (JS for React) |
| Diffs per rendering update | one | one per commit |
| Batch applied | in the main-queue block | next `DISPATCH_UI` frame, or inline on the UI thread |

Two experiments change Android's column. With Props 1.5 alone (status: SKILL.md, Active seams), `schedulerDidFinishTransaction` does nothing and `schedulerShouldRenderTransactions` pulls once, on its caller's thread (JS for React). The pull model (Status), which requires Props 1.5, only records the coordinator there, and the UI thread pulls, diffs and applies the batch at its next dispatch.

The `ReactCxxPlatform` host (`ReactCxxPlatform/react/renderer/scheduler/SchedulerDelegateImpl.cpp`) pulls like iOS, in `schedulerShouldRenderTransactions`, and hands the transaction to its `IMountingManager`; Fantom's `TesterMountingManager` is one.

The per-commit model exists because of Android's props representation: "The raw props changeset is passed through to Android, and must be available for the Android mounting layer to correctly apply changes", so collapsing A → B → C into one diff can "observe only the B → C props change" (849da2146ca). Props 1.5 accumulates props across commits and removes that need, which is why the pull model requires it. Two more consequences hold wherever the committing thread pulls, that is, outside the pull model. The pull (under the coordinator's mutex) and the step that queues its result (the append to `pendingTransactions_`, or with Props 1.5 alone `executeMount` under `FabricMountingManager::commitMutex_`) are separate critical sections, so pull order holds only while one thread commits to a surface, and the animation backend's UI-thread commits add a second (`animation.md`, "Hazards a reviewer checks"). And because the base advances at pull time, `UIManager::reportMount`, which hands mount hooks the base revision, can report one the UI thread has not mounted yet.

## iOS mounting layer — `React/Fabric/`

`RCTScheduler` wraps `Scheduler`; `RCTSurfacePresenter` is its delegate and owns `RCTMountingManager` (`React/Fabric/Mounting/`). All mounting runs on the main queue (`RCTAssertMainQueue` throughout).

- **Re-entrancy.** `initiateTransaction:` loops on `_transactionInFlight` and `_followUpTransactionRequired`, so a commit that mounts synchronously during a mount (a state update from a view callback, with `EventQueue::UpdateMode::unstable_Immediate`) is applied right after the current transaction, in the same run-loop turn, never inside it.
- **`RCTPerformMountInstructions`.** Create dequeues a view (no props yet). Insert applies everything (props and state with nil old values, the emitter, layout against `EmptyLayoutMetrics`, `finalizeUpdates:` with every bit) and then `mountChildComponentView:index:`, so a move re-applies everything. Update calls only the methods whose input changed (by pointer for props, state and emitter) and `finalizeUpdates:` with that mask. Remove calls `unmountChildComponentView:index:`; Delete enqueues the view for recycling.
- **Recycling** (`RCTComponentViewRegistry`) covers every component view: a pool per `ComponentHandle`, capped at about 1024 and emptied on memory warnings. Delete calls `prepareForRecycle` (or `invalidate`, when the pool is full or the class returns `NO` from `+shouldBeRecycled`). What a recycled view must reset, and when to opt out, is `components.md`'s ("iOS component views").
- **`RCTMountingTransactionObserving`**: views whose class implements it get will- and did-mount callbacks for every transaction of their surface; "Any thoughtless or suboptimal implementation of this protocol will slow down the whole app."
- **Props are typed C++ objects** and nothing is serialized, legacy-interop components aside. iOS has no view preallocation. Component view classes come from `RCTComponentViewFactory` (`components.md`).

**Design rule:** Component views keep any subviews they add for themselves out of the indexed child list. What they diff against, and how they return to a reusable state, is `components.md`'s ("iOS component views").

## Android mounting layer — `java/fabric/` and `jni/fabric/`

`FabricUIManagerBinding` (the C++ `SchedulerDelegate`) → `FabricMountingManager` (builds batches, calls JNI) → `FabricUIManager.java` (JNI entry points and the `DISPATCH_UI` frame callback) → `MountItemDispatcher` → `MountingManager` → one `SurfaceMountingManager` per surface, mapping tags to `ViewState`s.

**`FabricMountingManager::executeMount`** turns mutations into `CppMountItem`s, which reference the transaction's `ShadowView`s instead of copying them, so the transaction must outlive the batch build.

- Create is skipped for a tag already allocated by preallocation (below). Insert adds UpdateLayout and, where they apply, UpdateState, UpdatePadding, UpdateOverflowInset and UpdateEventEmitter items (and UpdateProps under Props 1.5), skipping the state and emitter that a Create in the batch already passed. An Update becomes one item per changed aspect.
- **Virtual views** (old and new layout metrics both empty: nested `Text`, whose Android `TextShadowNode` forms a view but has no layout) exist so the platform can keep their event emitters. They get a `ViewState` with no `View`, and their Insert, Remove and every update except the event emitter are dropped. The maximum `orderIndex_` sorts them after real views so they never shift indices. `ShadowViewMutation.h` calls the mechanism "DEPRECATED".
- **Reordering.** By default Create, Insert and Remove keep differ order, then come grouped UpdateProps, UpdateState, UpdatePadding, UpdateLayout, UpdateOverflowInset and UpdateEventEmitter items, then all Deletes. The code's own warning: "FIXME: this optimization is incorrect when multiple transactions are merged together", since a merged batch can Delete and then Create one tag. `disableMountItemReorderingAndroid` keeps differ order.

**The batch** (`IntBufferBatchMountItem`) is one `int[]` and one `Object[]` per surface: the ints cross JNI in a single `SetIntArrayRegion`, and one `createIntBufferBatchMountItem` and one `scheduleMountItem` call hand it to Java. Instructions are runs of a power-of-two type with fixed-size int arguments, objects read in step. The writer (`getIntBufferSizeForType`, `getObjectBufferSizeForType`, the `write*MountItem` functions) and the reader (`java/fabric/mounting/mountitems/IntBufferBatchMountItem.kt`) change together. The format replaced one Java `MountItem` per mutation, whose JNI round trips and allocations cost memory and GC (2cd89d040b5). Lengths cross as integer device pixels: the writer applies `round(value * pointScaleFactor)` to the frame's origin and size and to the overflow insets, and `floor` to the content insets (UpdatePadding). UpdateLayout carries that frame and the `parentTag`, because the parent's `needsCustomLayoutForChildren` decides whether the child is laid out: a wrong `parentTag` from the differ is an Android bug.

**Dispatch** (`MountItemDispatcher.dispatchMountItems`, UI thread): view commands first (unless `disableEarlyViewCommandExecution`), then pending pre-mount items, then pulls of attached surfaces (pull model), then mount items, each batch executed whole and in order. Batches wait for the Choreographer `DISPATCH_UI` callback (`FabricUIManager.DispatchUIFrameCallback`), which also merges pending React revisions under `enableFabricCommitBranchingMergeOnMainThread` (`fabric.md`), drives C++ animations and drains the preallocation queue; on the UI thread `scheduleMountItem` dispatches inline. Dispatch is not re-entrant: items queued during one wait for the next frame unless `enableFollowUpMountItemDispatchAndroid`, the counterpart of iOS's follow-up loop. Items for a surface whose root view is not attached wait until it attaches. While the host is paused, nothing re-arms the callback: `FabricUIManager.onHostPause` removes it, and `DispatchUIFrameCallback.schedule()` returns early until `onHostResume`. So batches from JS-thread commits made in the background wait (a commit on the UI thread still dispatches inline, along with everything queued), then execute together in the first frame after resume, ahead of that frame's `TIMERS_EVENTS` timers and event beat. iOS has no such pause.

**`SurfaceMountingManager`** is defensive where iOS asserts: a missing `ViewState` is a soft exception. `deleteView` drops one tag and destroys its state and event emitter wrappers eagerly (the emitter "holds onto a JSI::Pointer"), but "we do not handle deleting descendants of the View"; a view under an active touch is deleted when the touch ends.

**View preallocation.** `UIManager::createNode` → `schedulerDidRequestPreliminaryViewAllocation` → `maybePreallocateShadowNode` queues the `ShadowView` of a `FormsView` node created off the UI thread. The UI thread drains the queue each frame into `PreAllocateViewMountItem`s, which create the view with its initial props and state (no event emitter) within half a frame's budget and before mount items; queueing keeps the JNI calls, the expensive part, off the JS thread (7d17ae4d3b3). A family destroyed before any commit includes it destroys its preallocated view (`onFamilyDestroyed`). The drain skips families a commit already holds ("Once a family is part of a committed tree, its view is executeMount's to create"), since registering one can leave a tag allocated with no view, and its next Create is skipped.

**Recycling** is per `ViewManager` and off unless `enableViewRecycling`: the view, text and scroll view managers call `setupViewRecycling()`; `onDropViewInstance` pushes a view that `prepareToRecycleView` reset onto a per-surface stack, and `createViewInstance` pops one.

**How props reach the view.** Which payload Java receives (Props 1.0, 1.5 or 2.0) is `components.md`'s ("What Java receives"). Under 1.0, which sends each commit's JS payload, two consequences belong to mounting: a diff that collapses commits loses props, which is why Android diffs per commit ("When transactions are pulled"), and since a Create carries the same payload, unflattening an already committed `<View>` gives its new host view only the props that changed in that commit. `MapBuffer` is not a props format (`android.md`, "The JNI boundary").

**Design rule:** Android mounting code must hold up when one tag is preallocated, created, deleted and created again within frames it cannot see, under both the per-commit and the pull model. Never infer "view exists" from C++ bookkeeping alone, never let a skipped Create leave a tag allocated with no view behind it, and say which props representation a change assumes.

## Cost model

- **Diff:** each changed node slices all of its children in both revisions, building a `ShadowView` (three `shared_ptr` copies plus layout metrics) for every child and hoisted descendant; a layout change high in the tree yields one Update per host view whose frame moved.
- **Mutations:** every host view in a removed subtree gets its own Remove and Delete; an Android `RemoveDeleteTree` shortcut was removed as not worth "the complexity and platform divergence it introduced" (b1405b5a815). A flattening toggle deletes or creates the view and reparents every hoisted child.
- **Per mutation:** on Android, each Create, UpdateProps and UpdateState allocates JNI objects, and Java converts the map and calls one setter per prop; Props 1.0 sends small deltas but forces a diff per commit, 1.5 merges maps on every clone and 2.0 compares typed fields.

**Design rule:** Say which thread pays for new mounting work (the diff is main-thread time on iOS, JS-thread time under Android's per-commit model, UI-thread time under its pull model) and how it scales with host views, children of changed nodes and props per update; measure on a low-end Android device as well as on iOS.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Android pull model: the UI thread pulls, diffs and applies | experimental | `enableMountingCoordinatorPullModelAndroid`: false, stage `none`; requires Props 1.5 |
| Preallocated view's Insert sends only props changed since preallocation | experimental | `enablePreallocatedPropsDiffOnInsertAndroid`: false, stage `none`; needs Props 1.5 |
| Android batches in differ order; same-frame follow-up dispatch; view commands in mount-item order | experimental | `disableMountItemReorderingAndroid`, `enableFollowUpMountItemDispatchAndroid`, `disableEarlyViewCommandExecution`: false, stage `none` |
| Idle `DISPATCH_UI` callback stops re-arming (Android) | experimental | `disableIdleMountItemFrameCallbackRearmAndroid`: false, stage `experimental`; inert while `cxxNativeAnimatedEnabled` or `useSharedAnimatedBackend` is on |
| Android view preallocation | default | Kill switches `disableViewPreallocationAndroid` and `disableImageViewPreallocationAndroid` (no consumer): false, stage `none`, expected to stay false |
| Android view recycling | experimental | `enableViewRecycling`: false, stage `none`; per-component flags (View, Text: true; ScrollView: false) apply only under it |
| `Hidden` trait on Android (`display: none` deletes host views) | experimental | `useTraitHiddenOnAndroid`: false, stage `none`; always on iOS |
| Differ skips unchanged children | experimental | `skipUnchangedChildrenInDifferentiator`: false, stage `none` |
| View culling and `ShadowNode`'s uncullable-trait propagation | experimental | `enableViewCulling`: false, stage `none`; `viewCullingOutsetRatio`: 0 |
| Old base revision released on a low-priority thread | experimental | `enableDestroyShadowTreeRevisionAsync`: false, stage `none` |
| Android virtual views (`mutatedViewIsVirtual`) | legacy | None; documented as deprecated, still used by nested `Text` |
| `MountingCoordinator::hasPendingTransactions` and Android's `didPerformAsyncTransactions` bookkeeping | legacy | None; `hasPendingTransactions` has no caller |
| `RCTSurfacePresenter` `addObserver:` mount callbacks | legacy | None; deprecated for `RCTMountingTransactionObserverCoordinator` |
| MapBuffer view props, the `RemoveDeleteTree` instruction, the LIS reorder, iOS view preallocation | removed | None |

## Direction

- **Android converges on the iOS model**: one diff per rendering update, pulled and applied on the UI thread, with props that survive collapsed commits (Props 1.5 or 2.0). Evidence: `MountingCoordinator.h`, where `didPerformAsyncTransactions` "can be removed when it's migrated to a pull model (as the rest of platforms)" (2024), and the experimental pull model built on Props 1.5. Build new Android work to hold under both models and all three props representations, and add nothing per commit.
- **The differ gets cheaper by doing less, not by being rewritten**: identity pruning, skipping unchanged children, and no culling-context copies with culling off; a longest-increasing-subsequence reorder was built behind a flag and removed unshipped (9f4513c7516). Reduce the differ's input rather than change what it emits.
- **Flattening errs toward preserving semantics.** Each semantic-loss fix added a stacking-context condition (live regions, container accessibility props and `box-only`); relaxations removed conditions that turned out not to need the view or its stacking context, such as absolute positioning (a2e46e43fb9) and `onLayout` (4b7face7216). New View props declare their trait.
- **Main-thread work should scale with what is on screen** (Samuel Susla, 947d9c38975): view culling and Android recycling are the mechanisms. Build visibility-dependent work on them rather than a parallel mechanism.
