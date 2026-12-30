# 18. Deterministic Replay Lab

Record a session from an original simulation game and use it to spot rule changes.

**Time:** about 12–18 hours

Before you start, you should know ticks and state serialization.

## What to build

- Record an initial fixture seed, version and numbered player inputs.
- Replay using the same fixed tick duration.
- Compare a small stable state snapshot after each tick.
- Report the first divergence.

## Sample fixture

Fixture starts x=0 and reward=0. Inputs: right, wait, right, left. A right moves +1, left -1; reaching x=2 first time adds reward 5. Use a changed rules fixture where right moves +2.

## Build and check

1. Record original positions 1,1,2,1 and rewards 0,0,5,5.
2. Replay from the initial state and compare all four records exactly.
3. Replay under the changed movement rule and report divergence at tick 1.
4. Remove the tick 2 input and reject the log as incomplete before replaying.

## Hints

- Record logical state rather than draw calls or frame lengths.

## Extra challenge

Add versioned migration for an older log format.
