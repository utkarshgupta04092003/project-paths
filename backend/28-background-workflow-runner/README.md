# 28. Background Workflow Runner

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Run tasks in order and keep going from the last saved step after failure.

## Sample setup

Build a workflow with three steps named Read orders, Sum amounts, and Save report.

## Build and check

1. Run all steps and show their order and status.
2. Stop a worker after Sum amounts. Restart and resume at Save report using the stored sum.
3. Make Save report fail once and retry. Preserve one final report.

## Hints

- Save each step's result before moving to the next step.

## Extra challenge

Allow two independent steps to run at the same time.
