# 09. Dungeon Generator

Build a treasure hunt in dungeons made by your own code from a seed (a starting number). Players get new maps, and can share a good one by its seed.

**Time:** about 18–26 hours

Before you start, you should know how to use grids, pure functions (same input, same output), and breadth-first search (exploring nearest cells first).

## What to build

- Accept seeds 0–65,535; reject anything else. A seed always gives the same 30 by 20 map.
- Arrow keys move one cell. Walls block. The exit stays locked until all three treasures are collected.
- Start with fog. A cell stays seen once it is within 3 columns and 3 rows of the player.
- A **Route** button shows a shortest path from the player through all remaining treasures to the exit.
- At the unlocked exit, make a new level using the generator's latest state as its seed.
- Saving and reopening keeps the seed, position, treasures, and seen cells.

## Sample generator

For each random value, first set `state = (state × 75 + 74) mod 65537`. Then `r(n) = state mod n`. State begins as the seed.

Divide the map into zones of 10 by 10: three across, two down, numbered 0–2 on top and 3–5 below. In order, make one room per zone:

```text
w = 4 + r(4)
h = 4 + r(4)
x = zoneLeft + 1 + r(9 - w)
y = zoneTop + 1 + r(9 - h)
```

A room's center is `(x + floor(w/2), y + floor(h/2))`. Join centers in zone pairs 0–1, 1–2, 2–5, 5–4, 4–3. Each corridor is one cell wide: horizontal first, then vertical. Then draw `r(2)`: join 0–3 if 0, else 1–4.

Start at room 0's center; exit at room 3's center. Put treasures at the top-left cells of rooms 1, 2, and 4.

## Build and check

1. Seed 0: room 0 is `x=3, y=1, w=6, h=4`.
2. Seed 1: rooms as `(x,y,w,h)` are `(2,1,5,5)`, `(12,2,7,7)`, `(23,1,4,5)`, `(4,15,4,4)`, `(15,13,4,6)`, `(21,14,6,5)`. Corridor 0–3 is added. There are 199 floor cells. Generate it twice and compare.
3. Play seed 1: start `(4,3)`, 49 cells seen. Route is 68 steps. Press Up three times: the third is blocked at `(4,1)`. Restart, press Right twice and Down 14 times: the exit at `(6,17)` is locked. Save, reopen, and check the state.
4. Restart, follow the route, and finish. The next seed is 32274. Test seeds 0–999: every floor cell is reachable from start. Reject -1 and 65,536.

## Hints

- Build the map without drawing anything, so tests can call it.
- For the route, measure distances between key places, then try every treasure order.

## Extra challenge

Add guards that move only when the player moves.
