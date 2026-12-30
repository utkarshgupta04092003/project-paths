# 15. Garbage Collector Simulator

Simulate tracing collection over a small heap graph.

**Time:** about 13–19 hours

Before you start, you should know directed graphs and worklists.

## What to build

- Start from declared roots.
- Mark every reachable object once.
- Reclaim unmarked objects in ascending ID order.
- Ignore dangling references with a diagnostic rather than crashing.

## Sample fixture

Objects A→B, B→C, C→B, D→E, E→D, F→Z. Roots A and F; Z is absent.

## Build and check

1. Mark A,B,C,F and emit one diagnostic for Z.
2. Sweep and reclaim D,E in that order even though they reference each other.
3. Drop root F: next collection reclaims F and retains A,B,C.
4. Drop all roots: final sweep reclaims A,B,C.

## Hints

- Mark an object before adding its children to the worklist.

## Extra challenge

Record maximum worklist size on two different traversal strategies.
