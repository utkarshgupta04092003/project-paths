# 21. Seeded Tile Economy

Build an original puzzle about placing solar collectors on a small cooperative map.

**Time:** about 15–21 hours

Before you start, you should know arrays and reproducible random choices.

## What to build

- Score collectors by tile yield.
- Forbid occupying the same tile twice.
- Deduct placement cost.
- Let a repeatable input sequence generate the map.
- Compare two simple policies with identical maps.

## Sample fixture

Use fixed map fixture yields [5,1,4,2] in cell order and placement cost 2. Start with exactly two placements available. Greedy picks largest available yield; linear picks leftmost available cell.

## Build and check

1. Place on cell 1 (zero-indexed), see net -1 and one placement left.
2. Try cell 1 again: reject and keep net and remaining placements unchanged.
3. Run a fresh greedy simulation: cells 0 and 2, net 5. Run linear: cells 0 and 1, net 2.
4. Generate a series twice with the same seed and compare exact maps and policy results.

## Hints

- Separate generated values from the policy evaluation loop.

## Extra challenge

Create rare tiles whose yield changes with neighbors.
