# 47. Distributed Task Lease Service

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Let one worker claim work for a short time and recover abandoned leases.

## Sample setup

Use one waiting job and two workers. A claim lasts 30 seconds.

## Build and check

1. Let both workers claim at once. Check that only one gets the job.
2. Stop the worker. After 30 seconds, let the other worker claim and finish the job.
3. Allow the first worker to send a late finish message. Keep the second worker's result.

## Hints

- Attach a unique claim token to each finish request.

## Extra challenge

Allow a live worker to extend a claim while it is still valid.
