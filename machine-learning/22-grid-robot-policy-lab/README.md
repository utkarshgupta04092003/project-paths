# 22. Grid Robot Policy Lab

Build a simulator where a cleaning robot works out the best way to its charger while avoiding a puddle. It helps a made-up robot club see how planning from rewards works.

**Time:** about 10–14 hours

Before you start, you should know grids, loops and taking the largest of several values.

A policy says which move to make in each square. A square's value is the total future reward from it, where each later step counts for less.

## What to build

- Read a map of equal-length rows: `.` floor, `#` wall, `P` puddle, `G` charger. Reject other characters or no charger.
- Moves are Up, Right, Down, Left. Moving into a wall or off the map leaves the robot in place.
- A move that takes the robot into `G` gives +10, and into `P` gives −8. Any other move, including a blocked one (even while in `P`), gives −1. The run ends at `G`, whose value is 0.
- The discount is 0.5: `move value = reward + 0.5 × value of the square reached`.
- Value iteration: start all values at 0. In each sweep, set every square to its best move value, using only the previous sweep's values. Stop when no value changes by more than 0.000000001.
- The policy picks the best move; ties follow Up, Right, Down, Left.
- Policy evaluation: the same sweeps, but use a given move in each square instead of the best.
- Show values and arrows, simulate from any floor or puddle square with a step limit, and save the policy.

## Sample data

```
...G
.#.P
....
```

Name the squares `a b c G` (top), `d # e P` (middle), `f g h i` (bottom).

## Build and check

1. Sweep 1 gives c and P value 10, all other squares −1. After sweep 2: b 4, c 10, e 4, P 10, others −1.5.
2. Values settle after sweep 5; sweep 6 changes nothing. In order a, b, c, d, e, P, f, g, h, i: 1, 4, 10, −0.5, 4, 10, −1.25, −0.5, 1, −0.5.
3. Arrows in the same order: Right, Right, Right, Up, Up, Up, Up (a tie with Right), Right, Up, Left. From i the robot goes h, e, c, G, avoiding the puddle. Its discounted return (each reward halved once more than the one before; the first counts fully) is −0.5.
4. Evaluate "always Right": 1, 4, 10, −2, −9, −2, −2, −2, −2, −2, within 0.000001. From d with a 20-step limit it stops without reaching `G`. Then change the puddle reward to −2: only i changes, to value 3 and arrow Up. Save, restart, and follow i to `G` in two moves.

## Hints

- Write one `step(square, move)` function that returns the next square and reward.
- Keep two value tables and swap them.
- Draw the grid after each sweep.

## Extra challenge

Let each move slip sideways with a chance of 0.1 each way, and plan with average values.
