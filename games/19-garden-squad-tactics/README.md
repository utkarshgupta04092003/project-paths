# 19. Garden Squad Tactics

Build a turn-based puzzle where two gardeners bring a garden into bloom before a heatwave ends it. Players plan where to stand and who waters what.

**Time:** about 13–18 hours

Before you start, you should know grid movement, game states and basic coordinate geometry.

## What to build

- Each round, gardeners A and B get 3 action points each and act in any order. Click a gardener, then use arrows to step, or click a tree to water. E ends the round; R restarts.
- A step costs 1. Walls, trees, gardeners and the board edge block it.
- Watering a tree directly up, down, left or right costs 1. Spraying costs 2 and reaches a tree at distance 2–4 (`|dx| + |dy|`) with a clear view. Each adds 1 water.
- The view is a straight line between cell centres. It is blocked only if it passes through the inside of a wall square. Touching a corner does not block. Trees and gardeners do not block.
- A tree can be watered once per round, by either gardener. At its needed water it blooms and takes no more.
- At round end, each unbloomed tree not watered this round loses 1 water, never below 0.
- All trees blooming wins at once. If round 3 ends first, you lose. A rejected action costs nothing.
- Test mode accepts actions as text.

## Sample garden

`(x,y)` starts at the top left. `#` is a wall. Digits are trees and the water each needs.

```text
......2
.A.#...
...#.2.
.B.....
1...#..
```

## Build and check

1. Round 1: A steps right to `(2,1)`. Another step right is blocked. A spray at tree `(5,2)` is blocked by the wall at `(3,1)`. A has 2 points. A steps up, then right, to `(3,0)`. B sprays tree `(0,4)`, which blooms, then steps right to `(2,3)`. End the round.
2. Round 2: B sprays `(5,2)`; the line only touches a wall corner. B steps right to `(3,3)`. A steps right to `(4,0)` and tries to spray `(5,2)`: rejected, already watered, 2 points left. A sprays `(6,0)`. End the round. Both trees have 1 water.
3. Round 3: A steps right to `(5,0)` and waters `(6,0)`, which blooms. B sprays `(5,2)`: it blooms and you win, with 1 point left on each gardener.
4. Replay rounds 1 and 2, then end round 3 with no actions. Both unbloomed trees drop to 0 and the game is lost. Restart restores positions, water, points and round 1. Ending three rounds with no actions also loses.

## Hints

- Check an action fully before changing points or water.
- For the view test, check which side of the line each corner of a wall square is on. Doubling all coordinates keeps the numbers whole.

## Extra challenge

Add a puddle tile that makes a step cost 2, and design a garden that uses it.
