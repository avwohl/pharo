# Proposed TaskIt repair plan for Pharo 15

The same symptom can have several causes. A future can time out if a worker never receives the task. A timer can also cancel the wrong task, or a caller can miss the result. Each fix needs a test that distinguishes these cases.

## First two changes

These fixes can land independently. Each branch starts from Pharo15.

| Change | Failure | Test |
| --- | --- | --- |
| [#20797 · Return the worker after a handled error](https://github.com/pharo-project/pharo/pull/20797) | A task raises an error. The worker stays alive but never returns to the available workers in `TKTWorkerPool`. | In a pool of one, the handler receives the error and the next future returns 42. |
| [#20798 · Limit a timeout to its own task](https://github.com/pharo-project/pharo/pull/20798) | A failed task can still appear to run. Its timer can cancel the next task on the same worker. A timeout can also leave a worker asleep on a semaphore. | After an error or a timeout, check that the worker can run the next task. |

I tested the two fixes separately with Pharo 15 build 355 on macOS arm64. All 110 TaskIt tests for the worker fix and all 111 for the timeout fix passed on both Cog and iospharo. With both fixes, all 112 tests passed on each virtual machine (VM).

## Next steps

1. **Protect tasks in the common pool.** The default runner uses `TKTCommonQueueWorkerPool`. A worker can take a task before it records that it is busy. Count only workers that wait on the task queue. Check the wait again when the pool removes a worker. Review the timeout fix first because this change increases worker reuse.
2. **Check the watchdog.** A late check can restart a stopped pool or worker. Give the common pool control of its workers. Test standalone workers separately, including checks before the first start and after a stop.
3. **Deliver each future to all callers.** Test success and failure with several callers. Register a callback while the result arrives. Verify that each callback runs once. A prototype changed when a caller could resume relative to a local callback. Settle that order before submission.
4. **Report work before dispatch.** A pool can report free while work waits for dispatch. Spotter uses that answer. A prototype also reported busy when an empty pool started. Cover both cases before submission.

## Decisions for review

- When `stop`, `reset` or `purge` discards a task, should its future report cancellation? Keep queued tasks that can still run after a restart.
- If a caller and a worker specify different error handlers, which one should handle a queued task?
- If the pool limit falls to zero while a worker is busy, should the worker finish its current task and then pause?

## Related work

- [AtomicSharedQueue wakeups, PR #20569](https://github.com/pharo-project/pharo/pull/20569) covers a reader that can stay asleep while work remains in the queue. The two initial TaskIt fixes work without this change.
- [Earlier common pool changes, PR #20634](https://github.com/pharo-project/pharo/pull/20634) protect workers as they wake. A worker that already holds a task can still wait on another semaphore.
- **Process state in the image.** A process can resume while a caller checks its old context. `Process>>state` can then report that a live worker has terminated. I reproduced this on both VMs. This needs a separate review because callers outside TaskIt also use that method.

[View the plan on awohl.com](https://www.awohl.com/smalltalk/taskit/)
