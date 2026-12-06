# The event loop: RuntimeScheduler

This reference covers `RuntimeScheduler_Modern`, the event loop that runs all JavaScript in bridgeless React Native: tasks, priorities and yielding, the microtask checkpoint, the tick and its "update the rendering" steps, synchronous access from another thread (`executeNowOnTheSameThread`), timers, animation frames and idle callbacks, and the per-task revision lock as the loop sees it. Paths are relative to `packages/react-native/`; `renderer/` abbreviates `ReactCommon/react/renderer/`, `private/` paths are relative to the repository root, and React-side paths are relative to `packages/` in the React repository. Neighbors: `runtime.md` owns `ReactInstance`, the thread model, the executors and `CallInvoker`, and teardown; `fabric.md` the commit, revisions, the consistency manager and commit branching; `mounting.md` each platform's mount; `events.md` `EventBeat`, `EventQueue` and event priorities; `web-apis.md` the observers, the Performance APIs and the clock; `animation.md` the animation backend and `setNativeProps`; `testing.md` Fantom.

## One tick

Each instance runs JavaScript through one event loop, `RuntimeScheduler_Modern` (`renderer/runtimescheduler/`), a deliberate subset of the [HTML event loop processing model](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model): select a task, run it, perform a microtask checkpoint, update the rendering. The contract everything else follows from is RFC 0744's: "each **event loop iteration represents an atomic UI update**". What a task and its microtasks commit through React reaches the host platform together, after JS is done, and JS reads one shadow-tree revision per tick, advanced only by that tick's own React commits. `RuntimeScheduler` is a proxy that selects `RuntimeScheduler_Modern` whenever `enableBridgelessArchitecture` is on and otherwise `RuntimeScheduler_Legacy`, the bridge's scheduler (status: SKILL.md, Active seams), which has no microtask checkpoint, idle tasks or rendering step; `callExpiredTasks` is its remnant, a no-op in Modern. No step of the Modern tick has a gate of its own.

```
RuntimeScheduler_Modern::scheduleTask(priority, cb)        any thread
  lock schedulingMutex_; push Task{priority, cb, expirationTime = now + timeout(priority)}
  if the heap was empty and no loop is scheduled → post runEventLoop through runtimeExecutor_
runEventLoop(runtime)                                      one JS-queue item, on the JS thread
  while (task = selectTask()) && syncTaskRequests_ == 0    peek the top; pop canceled and finished tasks
    runEventLoopTick(runtime, *task)
runEventLoopTick(runtime, task)
  ScopedShadowTreeRevisionLock          held for the whole tick
  executeTask                           callback cleared before the call; a returned function is a continuation
  performMicrotaskCheckpoint            runtime.drainMicrotasks() until the queue is empty
  reportLongTasks                       measured before the rendering step
  updateRendering                       event timing → ResizeObserver → IntersectionObserver → pendingRenderingUpdates_
```

- **A task is a scheduler task, not a JS-queue item.** One `runEventLoop` item drains the heap and stops only when it is empty or a synchronous access is pending (`syncTaskRequests_`). Each scheduler task, each React scheduler callback included, gets its own checkpoint and rendering step: postTask-like semantics, unlike React's JS `Scheduler`, which "batches together multiple callbacks into a single browser macrotask, without yielding to microtasks in between" (`react-reconciler/src/ReactFiberRootScheduler.js`).
- **The sub-step order is fixed.** Which sub-steps do work depends on the registered delegates: `Scheduler` always registers event timing; the ResizeObserver and IntersectionObserver delegates register when their native modules connect, and those modules have flags (status: SKILL.md, Active seams). `renderer/runtimescheduler/tests/RuntimeSchedulerTest.cpp` pins the ordering contracts (`updateRenderingStepRunsDelegatesInOrder` among them) against both implementations over Hermes; Fantom's `runTask` drives the real loop at `ImmediatePriority` (`testing.md`).

## Tasks, priorities and yielding

| `SchedulerPriority` | Timeout added to the schedule time |
|---|---|
| `ImmediatePriority` (1) | 0 |
| `UserBlockingPriority` (2) | 250ms |
| `NormalPriority` (3) | 5s |
| `LowPriority` (4) | 10s |
| `IdlePriority` (5) | 5min |

- **Priority is a deadline.** `taskQueue_` is a `std::priority_queue` ordered by `TaskPriorityComparer`, which compares `expirationTime` alone: earliest deadline first, with no insertion tiebreak. Deadlines rather than ranks were chosen "to prevent starvation ... This stops higher priority tasks from preventing lower priority tasks from running" (06753d431af), as in React's JS scheduler. So a `NormalPriority` task scheduled 4.9s ago runs before a `UserBlockingPriority` task scheduled now, and tasks with equal deadlines run in either order. Idle tasks turn a custom timeout T under 5min into `timeout(LowPriority) + T` (`scheduleIdleTask`).
- **Yielding is cooperative and event-driven, never time-sliced.** `getShouldYield()` is true while a synchronous access is pending or when the heap's top is not `currentTask_`. The running task stays in the heap, so the top differs from it when a task with an earlier deadline arrives. It also differs with nothing more urgent to run: while a canceled task sorts first, and throughout a synchronous access, whose task is never in the heap, whenever anything is queued. React's `workLoopConcurrentByScheduler` calls it once per unit of work, so it is a hot path: a clock read and a shared lock. The old scheduler yielded to every `scheduleWork`; Modern was built "to reduce the amount of unnecessary interruptions of running tasks (via `shouldYield`) that are only used to schedule asynchronous tasks from native" (220dcdec3a5). Long tasks are measured to match: a long JS task is harmless "as long as the task checks whether it should yield in short intervals", so it counts as long only after 50ms without checking (15b8ac8db26).
- **Continuations and expiry.** A JS callback that returns a function keeps its task, and its deadline, in the heap (`executeTask`). JS callbacks receive `didUserCallbackTimeout` (the deadline had passed at start); React renders a timed-out task synchronously (`forceSync` in `performWorkOnRootViaSchedulerTask`), a check React calls defensive, on top of its own lane expiration. Every `ImmediatePriority` task starts timed out.
- **Cancellation is lazy.** `cancelTask` resets the callback, and `selectTask` pops dead tasks when they reach the top. `Task` is a `jsi::NativeState`, so JS holds task handles as plain objects (`renderer/runtimescheduler/primitives.h`).

**Design rule:** Choose the lowest priority that meets the latency need. An `ImmediatePriority` task (`scheduleWork`, a priority-less `CallInvoker::invokeAsync`, every timer) sorts ahead of everything whose deadline has not passed, so it makes a running concurrent render yield unless that render's deadline has passed too. Never rely on order between tasks of different priorities.

**Design rule:** Long JS work splits itself into tasks (`requestIdleCallback`, scheduler continuations) or checks whether to yield (`unstable_shouldYield` from React's `scheduler`, or an idle deadline's `timeRemaining()`). Nothing preempts it.

## Threads and lifetimes

| Entry point | Callable from | Notes |
|---|---|---|
| `scheduleTask`, `scheduleIdleTask` (`RawCallback` overloads), `scheduleWork` | any thread | take `schedulingMutex_`; the `jsi::Function` overloads serve the JS binding |
| `now` | any thread | `HighResTimeStamp::now` |
| `getShouldYield` | the thread holding the runtime | `markYieldingOpportunity` writes the long-task bookkeeping unlocked |
| `executeNowOnTheSameThread` | any thread but the JS thread | blocks the caller and runs one tick on it; re-entry inside a synchronous access is handled |
| `cancelTask`, `getCurrentPriorityLevel`, `scheduleRenderingUpdate` | the thread holding the runtime | no lock |
| `set*Delegate`, `setShadowTreeRevisionConsistencyManager` | `Scheduler` at construction (it unsets event timing when destroyed); the observer modules on `connect` and `disconnect` | raw and non-owning; the consistency manager and event timing delegate are atomics because `Scheduler` sets them from another thread |

"The thread holding the runtime" is the JS thread, or the caller's thread during a synchronous access.

**Lifetimes.** `ReactInstance` and two host objects own the scheduler: `nativeRuntimeScheduler` (`RuntimeSchedulerBinding`) directly, and on iOS and Android `nativeFabricUIManager`, whose `UIManager` keeps Fabric's runtime executor, which captures it (`RCTSurfacePresenter.mm`, `FabricUIManagerBinding.cpp`). So it normally dies while the runtime finalizes those host objects, as it must: its heap holds `jsi::Function`s, and "It must not be retained by anything beyond the runtime" (`RuntimeSchedulerCallInvoker.h`). Framework code finds it as a `weak_ptr` in `ContextContainer` (`RuntimeSchedulerKey`), and `CallInvokerImpl` locks a `weak_ptr` per call. Other strong holders break the rule: the platform's Fabric `Scheduler` and layout animation driver, which keep their own copies of that executor, so platform teardown releases them before the runtime (`runtime.md`); and each queued `requestIdleCallback` task (`NativeIdleCallbacks.cpp`), which keeps alive the scheduler whose heap holds it. `Scheduler`, `EventBeat`, `BufferedRuntimeExecutor`, the unbuffered executor and Hermes' event loop control (cleared in `~ReactInstance`) hold raw pointers or references and must not outlive the instance.

**Design rule:** Take the scheduler as a `weak_ptr` from `ContextContainer` and lock it per call. Never capture it strongly in work queued on it, or in anything that can outlive the runtime.

## How work enters the loop

| Source | Path | Priority |
|---|---|---|
| React render work | `nativeRuntimeScheduler.unstable_scheduleCallback` | from lanes (below) |
| React sync work | `queueMicrotask` (`supportsMicrotasks = true` in `react-native-renderer/src/ReactFiberConfigFabric.js`) | microtask of the current task |
| Native events | `EventBeat::induce` → `scheduleWork`: one task per beat for every queued event and state update (`events.md`) | Immediate |
| Synchronous events | `EventBeat::requestSynchronous` → `executeNowOnTheSameThread` | runs on the caller |
| Native async work | `CallInvoker::invokeAsync`, `AsyncCallback`, `ReactInstance::callFunctionOnModule` → `BufferedRuntimeExecutor` (`runtime.md`) | the caller's, default Immediate |
| Fabric's JS work (surface start, props, stop) | `scheduleWork` on iOS and Android, the buffered executor on the C++ host | Immediate |
| Timers, `requestAnimationFrame` | platform frame callback → `TimerManager::callTimer` → buffered executor | Immediate, a task per timer |
| `requestIdleCallback` | `NativeIdleCallbacks` → `scheduleIdleTask` | Idle |
| Bundle, `initializeRuntime`, segments, memory-pressure GC | `ReactInstance` → `scheduleWork` | Immediate |
| Hermes `IEventLoopControl::scheduleTask` (Hermes Workers) | `RuntimeScheduler_Modern::scheduleTask(std::function)` | Idle |

RFC 0744: "we need to make sure all JS tasks execute through it." The posts that bypass the scheduler run no JS of their own: the loop's own dispatch, Hermes event-loop-control registration, the capture block of a synchronous access, iOS `RCTInstance` invalidation, and Java work posted with Android's `ReactContext.runOnJSQueueThread`. With a DevTools host target even the loop's dispatch waits until the inspector has registered the instance (`devtools.md`).

**Order between channels.** Order holds only within one channel at one priority from one thread, where deadlines rise with submission time, and equal clock readings have no tiebreak. The buffered executor keeps submission order up to the scheduler and lets each item keep its priority, so once in the heap a later, more urgent item can overtake an earlier one. Two channels into one heap give no order at all, which is why `CallInvokerImpl` shares the module-call buffer: otherwise "native code that issues both cannot rely on the order it issued them in" (`CallInvokerImpl.h`). `RuntimeScheduler::scheduleTask` called directly (`RuntimeScheduler.h` is in the C++ API's frameworks tier; `RuntimeScheduler_Modern.h` is private) skips the startup buffer, so before the bundle has run it can overtake earlier buffered work (`ReactInstance::getRuntimeScheduler()`: "Should the RuntimeScheduler returned from this method be buffered?").

**Design rule:** Reach JS from C++ through the instance's `CallInvoker` or buffered executor (`runtime.md`), with an explicit priority when the work is not urgent, and use the `jsi::Runtime&` the callback receives; never cache it. Never post to the JS `MessageQueueThread` or call a raw `RuntimeExecutor` to run JS: that work gets no checkpoint, no rendering step and no revision lock, and a React commit made there reaches the host only at some later task's rendering step. Work that must stay ordered goes through one channel at one priority.

## React and the loop

- **React into the loop.** React's `scheduler` resolves to its native fork (`scheduler/index.native.js` → `scheduler/src/forks/SchedulerNative.js`), which reads `nativeRuntimeScheduler` once, at module load, and falls back to the JS `Scheduler` when the global is missing, so `ReactInstance::initializeRuntime` must install the binding before the bundle evaluates. React flushes `SyncLane` work in a microtask ("Synchronous work is always flushed at the end of the microtask, so we don't need to schedule an additional task.") and maps other lanes through `lanesToEventPriority`: discrete and continuous to `UserBlockingPriority`, default and transitions to `NormalPriority`, idle to `IdlePriority`; `ImmediatePriority` is only a fallback.
- **Native events into React.** The event task runs at `ImmediatePriority`; the React priority of what a handler does travels separately, set only around the handler call (`UIManagerBinding::dispatchEventToJS`, `events.md`). A discrete event's updates take `SyncLane` and render in that task's checkpoint; updates made outside a handler (timers, promise callbacks, observer callbacks) take `DefaultLane` and render in a later `NormalPriority` task.
- **One beat, one task.** Every event in a beat is dispatched before the task's checkpoint, so sync-lane updates from the whole beat render together and microtasks queued by one handler run after the beat's last event; the Web checkpoints after each listener. `onLayout` is an ordinary event, so it normally reaches JS in a later beat task than the React commit that produced it, and its updates render as a separate UI update (`events.md`, "Layout events"; RFC 0744 lists moving it to microtasks as a future extension).
- **Effects.** Layout effects run inside React's commit, before the rendering step, so their updates join the same hand-off. After a sync-lane commit React flushes passive effects before the commit returns; otherwise it schedules them as a separate `NormalPriority` task (`commitRoot` in `Libraries/Renderer/implementations/ReactFabric-*.js`).
- **`flushSync`.** `ReactFabric.flushSync` runs its callback at `DiscreteEventPriority` and flushes sync work before returning, so its commit joins the current tick's rendering step; `react-native` exports it as `unstable_flushSync`, behind `enableFlushSync` (status: SKILL.md, Active seams).

## Microtasks

The checkpoint drains the VM's microtask queue. `HermesInstance` creates Hermes `withMicrotaskQueue(enableBridgelessArchitecture())`, so Promise jobs and `queueMicrotask` (`NativeMicrotasks` → `runtime.queueMicrotask`) share one queue that runs only when the loop calls `drainMicrotasks`. (The in-tree `ReactCommon/jsc/JSCRuntime.cpp` queues only `queueMicrotask` host-side; its comment notes that JSC's built-in Promise jobs don't use that queue.) `setImmediate` is a deprecated shim over `queueMicrotask` (`Libraries/Core/Timers/immediateShim.js`), so it runs before rendering, not as a later task.

- **Checkpoints run** after every task, including one that threw (otherwise LogBox breaks, "as error reporting is implemented via microtasks", db1043dfbf1), and after each ResizeObserver callback. They don't nest (`performingMicrotaskCheckpoint_`), and a re-entrant synchronous access gets none of its own.
- **Draining is unbounded**, as on the Web, so a microtask that keeps queueing microtasks hangs the tick. Each throwing microtask goes through `handleTaskError` (Errors) and draining resumes; 255 throws in one checkpoint raise "Hits microtasks retries bound.", which escapes the tick.

**Design rule:** Work that must see the current task's results before rendering is a microtask; work that may render as a separate UI update is a task. Never call `drainMicrotasks` outside the loop: a consumer that runs JS during the tick does it through a hook the loop owns, and the loop performs the checkpoint.

## Update the rendering

`scheduleRenderingUpdate(surfaceId, fn)` queues a host-facing notification for the end of the tick and marks the surface as having pending updates. `Scheduler` (`renderer/scheduler/Scheduler.cpp`) queues three things: React's mount notification (`uiManagerDidFinishTransaction` defers `schedulerShouldRenderTransactions` only when `mountSynchronously` is false, which only `completeRoot` passes); view commands (`uiManagerDidDispatchCommand`), always; and, under commit branching, React-revision promotion (`uiManagerDidFinishReactCommit`, `fabric.md`). Accessibility events and JS-responder changes (`uiManagerDidSendAccessibilityEvent`, `uiManagerDidSetIsJSResponder`) are not deferred, so they reach the host ahead of the mount of anything React committed earlier in the tick.

The founding commit gives the reason: mounting each React commit as it came broke layout effects, which "are supposed to be blocking for paint", so the loop batches "all the notifications from the `UIManager` to `MountingCoordinator`", relying on the coordinator to "mount the last version of the tree for each surface ID the first time, and be a no-op the other times" (b5dae017f7f).

- **What is deferred is the hand-off, not the commit.** React commits, lays out and runs commit hooks on the thread holding the runtime, which is what lets layout effects read layout; when each platform pulls and diffs is in `mounting.md`.
- **Atomicity holds only for React's commits.** Every other commit defaults to `mountSynchronously = true` and notifies the host at once: native state updates, `setNativeProps_DEPRECATED`, and the animation backend's layout-prop commits from the UI thread (`animation.md`). `MountingCoordinator` keeps only the newest revision, so such a mount mid-tick also mounts any React commit whose notification is still queued. Commit branching (status: SKILL.md, Active seams) keeps React's commits on their own revision, out of such mounts, until the rendering step promotes them (`fabric.md`).
- **The queue belongs to the thread holding the runtime.** It is unsynchronized, and React's commit reaches it inside `ShadowTreeRegistry::visit`, holding the registry's shared lock, so the enqueue must stay a push, never a commit. Queued lambdas capture the platform delegate by raw pointer.
- **Observers around the drain** (`web-apis.md`). Event timing leaves entries whose surface has pending updates for the mount hook; the ResizeObserver commit hook, on any thread, wakes the loop with an empty `scheduleWork` task so the step runs; IntersectionObserver computes at mount, a deviation commented in `IntersectionObserverManager::updateIntersectionObservations`, and uses this step only for initial notifications.

**Design rule:** Anything a JS-thread task does that must reach the host after JS finishes goes through `scheduleRenderingUpdate`, never a direct host call or a synchronous mount. A new per-tick behavior is a delegate called from `RuntimeScheduler_Modern::updateRendering` at its position in the HTML "update the rendering" algorithm, with any deviation commented where it runs.

## Errors

`handleTaskError` calls `clearQueues()`, dropping every queued task, pending rendering update and pending surface, then `onTaskError_`, which `ReactInstance` reports to `JsErrorHandler` as fatal. "That stops queued work from being executed against state the error handler is about to tear down" (14184ec643a), rendering-update lambdas whose captured delegate the handler destroys included. Three paths are guarded: the task, its checkpoint, and the ResizeObserver step, which then skips the rest of the rendering step. `clearQueues` destroys the drained tasks after releasing the lock, because "task destructors may schedule work".

The event timing and IntersectionObserver delegates and rendering-update lambdas are not guarded: an exception there escapes `runEventLoop` to the runtime executor's fatal handler without clearing the queues. The finished task stays in the heap (only `selectTask` pops it), `isEventLoopScheduled_` is already false, and `scheduleTask` posts the loop only onto an empty heap, so nothing queued runs until a synchronous access reschedules the loop. The retries-bound error escapes the same way, but the last `handleTaskError` before it has emptied the heap and reset `isEventLoopScheduled_`, so the next task posts the loop as usual.

**Design rule:** Queued tasks and rendering updates must tolerate being dropped. A task whose failure must not be fatal catches its own errors, since an escaping one clears everyone's queued work. A new rendering step or rendering-update lambda must not throw, or must route its errors through `handleTaskError` as the ResizeObserver step does. Never destroy task-captured state while holding `schedulingMutex_`. A delegate destroyed with no error still leaves its queued lambdas dangling ("Closing that properly needs a runtime-scheduler-level shutdown signal", 9682967a09a), so release a delegate only after the work queued against it has drained, as iOS `RCTInstance` invalidation does by releasing the Fabric scheduler on the JS thread.

## Synchronous access

`executeNowOnTheSameThread(cb)` runs one tick on the calling thread. It increments `syncTaskRequests_`, so `getShouldYield` turns true and `runEventLoop` stops between tasks, then posts a capture block through `executeSynchronouslyOnSameThread_CAN_DEADLOCK` (`ReactCommon/runtimeexecutor/`). When the block runs, the JS thread hands over the runtime and parks while the caller runs `runEventLoopTick` with a local `ImmediatePriority` task: the task, the checkpoint, the rendering step and, on the iOS main thread, the mount, since `RCTMountingManager` mounts inline on the main queue. Afterwards it reschedules the loop if tasks remain, which works because `runEventLoop` calls `selectTask`, clearing `isEventLoopScheduled_`, even when it stops for the access. This is RFC 0744's design: with one tick as the unit, "we know exactly how much code to execute in the UI thread". The callers are synchronous events (`events.md`) and `CallInvoker::invokeSync`, which skips the startup buffer because "a synchronous call cannot wait for a flush that only happens once the bundle has run" (`CallInvokerImpl.h`).

- **Latency is the current task's.** The caller waits until the JS thread reaches a task boundary or React yields, so a long non-yielding task blocks the UI thread for its remainder.
- **Re-entry** from inside a synchronous access, on the thread running it (a `thread_local` runtime pointer set only there), runs the callback directly inside the outer tick, because "runEventLoopTick is not designed to be called on re-entries" (0fe234cb602). An ordinary tick on the JS thread doesn't set that pointer.
- **Deadlocks.** Called on the JS thread outside that scope, it waits on its own queue forever: `runOnQueue` is asynchronous on both platforms. If the JS thread is blocked in a synchronous call to the main thread while the main thread waits for the runtime, both hang. An iOS main-thread caller instead takes a coordinator that pumps work JS posts with `RCTUnsafeExecuteOnMainQueueSync` while it waits (`RuntimeExecutorSyncUIThreadUtils.mm`, `runtime.md`), which removes that deadlock for that primitive only; off-main callers, Android and the C++ host use the plain helper.

**Design rule:** Call `executeNowOnTheSameThread` only from a non-JS thread that the JS thread can never be waiting on, and keep the work to one event's worth: it runs on the UI thread with the JS thread stopped, after whatever the current task still has to do.

## A consistent view within a task

`runEventLoopTick` holds a `ScopedShadowTreeRevisionLock` for the whole tick, under which the consistency manager gives JS one revision per surface, captured at the tick's first read (`fabric.md`, "Reads: lookups and UI consistency"). It advances only with React: `UIManager::completeSurface` refreshes the capture after each successful React commit, so layout effects read their own commit. A native commit from another thread therefore shows up at JS's first read in a later task, or folded into React's next commit; an event beat flushes native state updates before dispatching events, so handlers see them; and a JS `setNativeProps` doesn't refresh the capture: read, `setNativeProps`, read in one task returns the old layout.

**Design rule:** A JS-facing read goes through the revision provider (`fabric.md`). A JS-thread commit that a later read in the same task must observe has to refresh the capture, as `completeSurface` does. Never expect a commit from another thread to show up mid-task.

## Timers, animation frames and idle callbacks

- **Timers.** `TimerManager` (`ReactCommon/react/runtime/TimerManager.*`) installs `setTimeout`, `setInterval`, `requestAnimationFrame` and their cancels as host functions; bridgeless has no JS timer layer. Timer state lives on the JS thread, and the platform registry only calls `callTimer(id)`, which posts the callback through the buffered executor as its own task, so no timer runs before the bundle has. On iOS and Android every timer, `setTimeout(fn, 0)` included, fires from the platform's next frame callback: `RCTTiming`'s display link (a sleep `NSTimer` for timers more than a second out and in the background), and `JavaTimerManager`'s `ReactChoreographer` callback, stopped while the host is paused and no headless task runs unless `keepTimersRunningWhileHostPausedAndroid`. `onHostResume` re-posts the callback, and its first frame calls every timer that came due during the pause, once each (intervals included); each call is its own `ImmediatePriority` task, so an event beat submitted after them waits for the whole burst (`JavaTimerManager.onHostResume`, `TODO(5195192)`). The C++ host's `PlatformTimerRegistryImpl` uses a delayed task thread.
- **`requestAnimationFrame`** "is the same as setTimeout(0)" (`TimerManager.cpp`) and passes `performance.now()` at call time rather than a shared frame timestamp, so several callbacks in one frame are separate tasks with separate rendering steps, not one step of the rendering algorithm. JS-driven `Animated` runs on it (`animation.md`).
- **`requestIdleCallback`** is an `IdlePriority` task with its own 50ms deadline ("we don't really have idle periods", `NativeIdleCallbacks.cpp`); `timeRemaining()` drops to 0 as soon as `getShouldYield()` is true, and `cancelIdleCallback` never throws, as on the Web. It is the named replacement for `InteractionManager` (`public-api.md`, Status).
- **The clock** is `HighResTimeStamp::now` (`ReactCommon/react/timing/primitives.h`), behind `unstable_now`, `performance.now()` and event timestamps; a deadline or timestamp compared with the scheduler must come from it (`web-apis.md`).
- `JSTimers`, `NativeTiming` and `queueReactNativeMicrotask` serve only the bridge.

## Where ordering belongs

The loop owns *when*; consumers own *what*. Steps run in a fixed order in `runEventLoopTick` and `updateRendering`, observers plug in as delegates or through a scheduler-owned invoker, and channels that must stay ordered are merged rather than taught to coordinate. The shared `CallInvoker` buffer follows this; most consumers still schedule themselves (`web-apis.md`): IntersectionObserver delivers in an `AsyncCallback` task, PerformanceObserver in an idle task per observer, MutationObserver in a microtask queued during React's commit, and the ResizeObserver hook wakes the loop with an empty task.

**Design rule:** When a feature needs X before Y, give the loop (`RuntimeScheduler`, or `UIManager` and `Scheduler` for host operations) the information to sequence them. Don't teach one consumer to flush another's pending work, and don't hand a consumer a raw checkpoint. The same goes for one owner flushing its own queue at each read or host operation that must see it: every new read site needs another flush, so give the pending work to the scheduler, which can apply it before reads and host operations.

## Status

Mechanisms listed in SKILL.md's Active seams are not repeated here; their status lives there.

| Mechanism | Status | Gate and OSS default |
|---|---|---|
| Queue clearing on a task, checkpoint or ResizeObserver error | default | none; its flag is removed |
| Immediate-mode (UI-thread) state commits from iOS `ScrollView`'s content offset and content view | experimental | `enableImmediateUpdateModeForContentOffsetChanges`, `enableImmediateUpdateModeForScrollContentView`: `false`, stage `none` |
| Android timers while the host is paused | experimental | `keepTimersRunningWhileHostPausedAndroid`: `false`, stage `none` |
| `setImmediate` and `clearImmediate` as a microtask shim | legacy | none; `@deprecated`, kept for compatibility |

## Direction

- **Closer to HTML's "update the rendering"**: long-task reporting, Event Timing and IntersectionObserver's initial notifications joined the tick in turn, and the `__docs__` README names animation frame callbacks as a next step; `requestAnimationFrame` as `setTimeout(0)` is the most visible gap left. Build a new per-tick behavior as a delegate in `updateRendering`.
- **The loop owns ordering**: the `CallInvoker` joined the module-call buffer and the ResizeObserver step got an invoker rather than a drain (Where ordering belongs). New consumers plug into the loop rather than scheduling or flushing themselves.
- **More synchronous UI-thread work**: synchronous events and immediate-mode state updates, on top of the per-task revision lock and, on iOS, the main-queue coordinator. New synchronous paths go through `executeNowOnTheSameThread`.
- **Explicit priorities from native**: `scheduleWork`'s header slates it for removal in favor of `scheduleTask` with the right priority, and `CallInvoker::invokeAsync` and `BufferedRuntimeExecutor::execute` carry one. New native-to-JS work passes a priority.
- **Legacy paths shrink**: `RuntimeScheduler_Legacy` goes with the bridge, and `RuntimeSchedulerCallInvoker` gives way to `ReactInstance::createJSCallInvoker()` (`runtime.md`, Status).
