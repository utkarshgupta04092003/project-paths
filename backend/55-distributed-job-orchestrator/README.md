# 55. Distributed Job Orchestrator

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Schedule connected jobs and recover when workers quit mid-run.

## Sample setup

Make a workflow where Load data runs before both Clean data and Count rows. Publish needs all results.

## Build and check

1. Run the workflow and check that the two middle jobs can run together.
2. Stop a worker halfway through one job. Finish after restarting another worker.
3. Make Clean data fail for good. Keep Publish blocked and show the reason.

## Hints

- Represent jobs and required earlier jobs as separate records.

## Extra challenge

Allow a run to resume after someone fixes one failed job.
