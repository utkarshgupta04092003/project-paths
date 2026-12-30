# 06. Platform Jumper

Build a side view level where a character runs, jumps, and reaches a flag. It lets players practise timing, and teaches you to make movement feel solid.

**Time:** about 14–20 hours

Before you start, you should know how to run a game loop, track position and speed, and check whether two rectangles overlap.

## What to build

- Tiles and the player are 10 by 10 units. `x` grows right, `y` down. The game runs 60 ticks (fixed steps) per second at any frame rate.
- Each tick, set `vx` to -2, 0, or 2 from the keys. A new jump press on the ground sets `vy = -10`; holding does not repeat it. Then set `vy = min(vy+1, 8)`.
- Move horizontally, then vertically. After each move, push the player out of solid tiles to the touched edge. A vertical hit sets `vy = 0`. Map sides are solid.
- The player is on the ground when a solid tile touches its bottom edge. Edges that only touch do not overlap.
- Overlap collects a coin (10 points), hits a spike, or reaches the goal and wins.
- A spike, or `y ≥ 70`, costs one of three lives and returns the player to the start. Coins stay collected. No lives means game over.
- A camera follows the player without moving past the level ends. Restart restores everything.
- Test mode starts paused; **Step** runs one tick.

## Sample level

```text
........................
........................
........................
..............C.........
.............###........
.S..C.............^...G.
#######..###############
```

`S` start, `C` coin, `^` spike (use the whole tile), `G` goal, `#` solid.

## Build and check

Hold Right throughout. "Jump on tick N" means step `N-1` ticks, then press jump before the next step. Restart before each check.

1. Without jumping, the first coin is collected on tick 11 (`x = 32`). The player starts falling on tick 30 and loses a life on tick 35.
2. Jump on tick 29. At tick 37, `y = 5`. The player lands on tick 48 at `(106,50)`. Jump again on tick 76. It lands on tick 95 at `(200,50)` and wins on tick 101 with score 10.
3. Jump on ticks 29 and 49. The second coin is collected on tick 64. On tick 65 the player lands on the platform at `(140,30)`. It walks off and hits the spike on tick 81: score 20, lives 2.
4. Jump on tick 29, then on tick 69 while under the platform: the player stays at `y = 50`. Keep going until the spike on tick 81. Repeat walking into hazards until game over. Check that drawing 30 or 60 times a second gives the same tick results.

## Hints

- Handling one axis at a time shows which edge to use.
- Show position, speed, and tick number on screen while testing.

## Extra challenge

Allow a jump for a few ticks after walking off a ledge.
