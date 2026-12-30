# 28. Background Workflow Runner

Build a runner that makes a sales report in three saved steps. It helps an office finish long tasks after a crash without starting over.

**Time:** about 8–12 hours

Before you start, you should know how to run a worker (a separate process for background work), save state in a database or file, and retry work that fails.

## What to build

- `POST /runs` takes `orders`, each with an `id` and a whole-number `amount` of 0 or more. Return `202` (accepted for later work) with a run `id`. Return `400` for a missing list, a repeated ID, or a bad amount. An empty list is valid.
- One worker runs the steps `Read orders`, `Sum amounts`, and `Save report`, in that order. It saves each result before starting the next.
- `GET /runs/{id}` returns `200` with `status` (`queued`, `running`, `done`, or `failed`) and `steps`. Each step has `name`, `status` (`pending`, `done`, or `failed`), and `attempts`.
- `GET /runs/{id}/report` returns `200` with `runId`, `count`, and `total` when the run is done, and `409` (conflict) before that or after failure. Unknown runs return `404`.
- A step gets at most 3 attempts. After the third failure, the step and run are `failed`.
- After a restart, the worker resumes unfinished runs. Done steps do not run again. Each run has at most one stored report.
- For testing, `POST /runs` accepts two optional fields. `stopAfter` names a step: the worker exits right after saving it. `failReportTimes` makes that many `Save report` attempts fail after the report is written, but before the step is marked done.

## Sample orders

| ID | Amount |
| :--- | ---: |
| o1 | 1200 |
| o2 | 350 |
| o3 | 450 |

## Build and check

1. Run it. Start the worker and post the orders. Get `202`. The run becomes `done`, each step has 1 attempt, and the report shows count 3, total 2000.
2. Crash and resume. Post with `stopAfter` set to `Sum amounts`. The worker exits. The first two steps are `done`, `Save report` is `pending`, the run is `running`, and the report returns `409`. Restart the worker. The run finishes with total 2000, and each step still shows 1 attempt.
3. Retry safely. Post with `failReportTimes` 1. The run becomes `done`, `Save report` shows 2 attempts, and storage holds exactly one report for this run.
4. Give up. Post with `failReportTimes` 3. The run is `failed` after 3 attempts, and its report returns `409`. Then post an empty list: count 0, total 0. Posting an amount of −5 returns `400`.

## Hints

- Ask which saved facts a brand-new worker needs to choose its next action.
- A step may run twice. Make its second run harmless.

## Extra challenge

Add two steps that do not depend on each other, and let them run at the same time.
