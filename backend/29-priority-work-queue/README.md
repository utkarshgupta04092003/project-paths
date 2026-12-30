# 29. Priority Work Queue

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Let urgent jobs run first while giving older jobs a fair chance.

## Sample setup

Create ten routine demo jobs and two urgent jobs. Use one worker.

## Build and check

1. Add the urgent jobs while routine work is queued. Run them first when a worker becomes free.
2. Keep adding urgent work and show that a routine job eventually runs under a clear rule.
3. Restart the worker while jobs are waiting and keep their priority and age.

## Hints

- Test scheduling separately from the work each job performs.

## Extra challenge

Let selected jobs have a due time as well as a priority.
