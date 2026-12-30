# 18. Object Lifetime Detective

Find why a fictional preview cache retains closed documents.

**Time:** about 12–17 hours

Before you start, you should know object references and your runtime's memory tools.

## What to build

- Track documents with stable IDs.
- Release cache and listener references on close.
- Count reachable document objects by tracing roots under test.
- Compare heap snapshots without assuming exact collection timing.

## Sample fixture

Open A and B. Each is retained by the document registry and an event listener. The buggy close removes only the registry reference. Cache and listener store start empty.

## Build and check

1. Open both and report reachable A,B.
2. Close A with the buggy path and verify A is still reachable via its listener.
3. Fix the lifecycle cleanup and rerun: after closing A, only B is reachable.
4. Open and close 100 distinct new IDs, retaining B; reachable count returns to one.

## Hints

- Trace paths from roots before choosing what needs disposal.

## Extra challenge

Repeat the exercise with a bounded preview cache and measure its size separately.
