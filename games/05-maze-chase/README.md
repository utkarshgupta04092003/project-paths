# 05. Maze Chase

Build a game where a runner collects dots while two chasers hunt through a maze. It challenges players to plan an escape.

**Time:** about 12–18 hours

Before you start, you should know how to use grids, queues, and shortest-path search (finding the fewest steps between cells).

## What to build

- Ticks (fixed steps) last 150 milliseconds at any frame rate. Each tick the runner moves, collects, and is checked for a catch. On even ticks H then A move, then check again.
- The runner takes the last pressed direction when that cell is open. Otherwise it keeps going, or stops at a wall.
- A dot scores 10. The power item `o` scores 50 and scares both chasers from that tick through 20 ticks later.
- A chaser picks the neighbor with the fewest path steps to its target. Ties go up, left, down, right. It waits if already there.
- H targets the runner. A targets two cells ahead of the runner; if that is not an open cell, or the runner has not moved, it targets the runner.
- A scared chaser picks the neighbor farthest by path from the runner, with the same tie order.
- Touching a scared chaser scores 200 and sends it home, no longer scared; it next moves on a later even tick. Otherwise touching loses one of three lives.
- A lost life resets positions, direction, fear, and tick count, not dots or score. Zero lives ends the game. Collecting every item wins.

## Sample map

```text
###########
#H.......A#
#.###.###.#
#....o....#
#.###.###.#
#....P....#
###########
```

`#` is wall, `P` the runner, `H` and `A` the chasers. Cells are `(column,row)` from `(0,0)` at top left.

## Build and check

Test mode starts paused; **Step** runs one tick. Press keys between steps.

1. Load the map: 29 dots and one power item. Press Down and step: the runner stays at `(5,5)`.
2. Restart. Press Left and step twice: runner `(3,5)`, H `(1,2)`, A `(8,1)`, score 20. Press Up and step twice: runner `(1,5)`, H `(1,3)`, A `(7,1)`, score 40. Step twice: the runner goes up and is caught on tick 6. Score 60, lives 2.
3. Start a new game. Press Up, step 3 times, press Right, step 4 times, press Down, step 3 times. On tick 10 the runner catches A at `(9,3)`. Score is 330, A is home, H is at `(1,4)`.
4. Start a new game and do step 2's keys three times: game over, score 60. Restart: all 30 items return. On a copy of the map with only the dot at `(4,5)`, press Left and step: you win.

## Hints

- Search outward from the target once, then compare the neighbor distances.
- Store the wanted direction apart from the current one.

## Extra challenge

Add a third chaser with its own targeting rule.
