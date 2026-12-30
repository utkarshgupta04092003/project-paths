# 13. CI Matrix and Cache Lab

Run one local pipeline under multiple configurations and measure what the cache saves.

**Time:** about 8–11 hours

Before you start, you should know basic CI and shell usage.

## What to build

- Run both environment variants.
- Isolate dependency cache keys by lock revision and platform label.
- Invalidate only affected keys.
- Compute an overall failure if any check fails.

## Sample fixture

Simulate platforms P and Q with lock revision L1. Q has one intentionally failing assertion until a configuration flag is fixed; each install writes a marker.

## Build and check

1. Run both variants from empty caches: expect two misses and one failed job.
2. Fix Q's flag without modifying locks: both jobs pass with two hits.
3. Switch only Q to L2: P hits and Q misses.
4. Run again: both hit; a failed check still fails the pipeline even on a cache hit.

## Hints

- Store dependencies separately from test results.

## Extra challenge

Compare branch-shared reads with branch-scoped writes.
