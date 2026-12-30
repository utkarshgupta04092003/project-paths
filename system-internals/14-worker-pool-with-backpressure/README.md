# 14. Worker Pool with Backpressure

Build a fixed worker pool for local tasks.

**Time:** about 12–17 hours

Before you start, you should know threads or async executors.

## What to build

- Use two workers and a one-slot waiting queue.
- Reject excess tasks with a busy result.
- Keep task failures isolated.
- Make drain wait for accepted jobs without accepting new jobs.

## Sample fixture

Submit A,B,C,D. A and B block on fixture barriers; C succeeds; D should overflow. A throws after release and B succeeds.

## Build and check

1. Start A and B, enqueue C, and verify D receives busy.
2. Release A: record one failed completion and see C start behind A's freed worker.
3. Start draining, attempt E and see a closed result. Release B and wait for drain.
4. Report two successful results B,C and one failure A with no active or waiting tasks.

## Hints

- Use synchronization primitives and barriers rather than test sleeps.

## Extra challenge

Add deadlines for jobs that remain in the waiting queue.
