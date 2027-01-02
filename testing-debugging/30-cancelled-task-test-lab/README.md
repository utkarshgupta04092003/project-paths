# 30. Cancelled Task Test Lab

Build a report publishing job that can be cancelled, and tests that cancel it at every possible moment. This guards against locks left behind and half-published reports.

**Time:** about 10–14 hours

Before you start, you should know functions, error handling, unit tests and what a lock is (permission that only one job can hold).

## What to build

- The job runs one step per `tick()`, so tests control time. No threads or sleeping.
- `cancel()` only sets a request. The next tick sees it and, instead of the step, does all cleanup and ends as `cancelled`.
- Cleanup undoes only what this job got, newest first: remove temp (temporary storage), close, unlock. Each at most once.
- After `publish` succeeds, or the job ends, `cancel()` answers `too late`. Otherwise it answers `accepted`, even when repeated.
- A failed step ends the job as `failed`, with the same cleanup.
- A failed cleanup is recorded, and the others still run. It does not change the result. After publishing, the job still ends `done`.
- If another job holds the lock, the `lock` tick does nothing and is retried next time.
- Each job sends its final result exactly once.

## Sample job

A fake store logs every call and can be told to fail a named one.

| Step | Action |
| :--- | ---: |
| 1 | lock |
| 2 | open |
| 3 | create temp |
| 4 | write part A |
| 5 | write part B |
| 6 | write part C |
| 7 | publish (all parts at once) |
| 8 | remove temp |
| 9 | close |
| 10 | unlock |

## Build and check

1. Run ten ticks. The result is `done`, with one published report and one call each of remove temp, close and unlock.
2. Cancel just before step k, for k from 1 to 10, on a fresh store each time. k=1: no cleanup. k=2: unlock. k=3: close, unlock. k=4 to 7: remove temp, close, unlock. For k=1 to 7 the result is `cancelled` and nothing is published. For k=8 to 10 the answer is `too late` and the result `done`. Across all ten runs there are 7 temp removals, 8 closes and 9 unlocks.
3. Fail step 2: `failed`, unlock. Fail step 5: `failed`, remove temp, close, unlock. Fail step 7: same cleanup, nothing published. Cancel before step 6 and make close fail: all three cleanups are tried, the result is `cancelled` and one error is recorded. Fail step 8: `done`, one error.
4. Job J1 takes the lock; J2 ticks once and waits. Cancel J2 twice and tick: `cancelled`, no cleanup, and J1 still holds the lock. Tick J1 three more times, so its next step is 5. Start J3, cancel J1 and tick J1 once: J3's next tick gets the lock.

## Hints

- Record each thing you got at the moment you got it.
- Generate the cancel points with a loop over the steps.

## Extra challenge

Let a cancel arrive while a step is running, and let that step finish first.

## Check your findings

| Fault | Right | Wrong |
| :--- | ---: | ---: |
| Cleanup runs in both cancel and final handlers | 1 unlock | 2 |
| Waiting job unlocks on cancel | J1 keeps lock | lock freed |
| Request checked only before step 1 | `cancelled` | `done` |
| Late cancel changes the result | `done` | `cancelled` |
| Failed close stops cleanup | unlocked | still locked |
