# 04. Report Job Queue

Build an API that creates sales reports in the background. A client can submit work, get a job ID right away, and check for the result later.

**Time:** about 8–12 hours

Before you start, you should know how to build an API and save records in persistent storage.

## What to build

- Accept a list of sales. Each sale has a category and a non-negative whole amount. Reject invalid lists before creating a job.
- Save the job and return HTTP 202 with its ID. Let clients look up the status by ID.
- Use a worker, a process that does work in the background, to make the report. The report gives a total for each category and an overall total.
- Show one of four states for each job. Use queued, running, done, or failed. Show the report only when done and a clear error when failed.
- Keep queued jobs across restarts. If the worker stops while running a job, make that job available to run again when the worker restarts. Save only one finished report for each job.

## Sample sales

| Category | Amount |
| --- | ---: |
| Books | 120 |
| Games | 80 |
| Books | 30 |

## Build and check

1. Pause the worker and submit the sample sales. Check for a job ID and a queued state. Start the worker and check that the finished report shows Books 150, Games 80, and a total of 230.
2. Submit a sale with a negative amount. Check that the request fails and creates no job.
3. Make the report step fail on purpose. Check that the job reaches failed and that another valid job can still finish.
4. Stop and restart the worker before a queued job starts, then repeat with another job already running. In both cases, check that the job eventually finishes with one report.

## Hints

- Start with one worker. Use stored job records so the worker can find work after a restart.
- Give the report the same job ID every time the work runs.
- See [Microsoft's guide to background jobs](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/background-jobs) for ideas about recovery.

## Extra challenge

Let a client cancel a queued job. Decide what should happen if the worker claims the job at the same time.
