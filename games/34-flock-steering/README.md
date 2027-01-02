# 34. Flock Steering

Build a herding game where you guide a dog to push sheep into a pen. Each sheep follows only local rules, yet the flock looks alive.

**Time:** about 13–19 hours

Before you start, you should know vectors (pairs of x and y values), distance and a fixed-step loop.

## What to build

- The field is 0–100 both ways. Each step, every sheep reads the same old positions and velocities; then all change together.
- **Neighbours** are other sheep at distance 10 or less. If there are any, add: `(their average position − own) ÷ 8`, plus `(their average velocity − own) ÷ 4`.
- For each neighbour at distance 4 or less, also add `(own − other position) ÷ 2`.
- If the dog is at distance 12 or less, add `(own − dog position) ÷ 4`.
- Add the total to velocity, limit each part to -3…3, then add velocity to position.
- A position past an edge is set to the edge, and that velocity part becomes 0.
- A sheep ending a step inside the pen (x 80–100, y 80–100) stays there and is ignored. All penned wins; a step limit of 600 loses.
- The player moves the dog 2 units per step, before sheep update. Restart restores the start.
- Offer a debug view of the ranges and pause with single step.

## Sample scenes

Run each separately. Positions and velocities are `(x,y)`. Without a listed dog, there is none.

| Scene | Sheep (position, velocity) |
| :--- | ---: |
| Alone | (0,0), (1,0) |
| Close pair | (50,50), (0,0) and (52,50), (0,0) |
| Range edge | (0,50), (0,0) and (10,50), (0,0) |
| Chased | (20,80), (2,2); still dog at (16,80) |
| Wall | (99,20), (3,0) |

## Build and check

1. Alone: positions `(1,0)`, then `(2,0)`. Wall: position `(100,20)`, velocity `(0,0)`.
2. Range edge: one step gives x values 1.25 and 8.75. At a starting gap of 10.5, neither moves.
3. Close pair, x only: step 1 gives 49.25 and 52.75; step 2 gives 47.5625 and 54.4375; step 3 gives 47.578125 and 54.421875. Swapping list order changes nothing.
4. Chased: step 1 gives `(23,82)`; step 2 gives `(26,84.5)`. Then make 12 sheep in a 4 by 3 block, 7 apart, starting at `(20,20)`. Record dog keys and replay them at two frame rates: final positions match.

## Hints

- Build a new list of sheep; do not edit the old one during a step.
- Compare squared distances to avoid square roots.

## Extra challenge

Add round bushes that sheep steer around, and design a harder pen.
