# 16. Orbit Cargo Launch

Build an aiming game where the player throws cargo pods past barriers into receiving rings. Players learn from each arc and adjust the next shot.

**Time:** about 11–16 hours

Before you start, you should know position, velocity (speed with direction), straight-line maths and a game loop.

## What to build

- A pod starts at `(0,0)`; `x` grows right and `y` up. The player sets `vx` from 1 to 10 (Left/Right) and `vy` from 0 to 12 (Up/Down), then presses Space. Values outside these limits cannot be launched.
- Use this physics step (called semi-implicit Euler): first add the level's wind to `vx` and -2 to `vy`, then add the new velocity to the position. Play one step every 250 ms of real time.
- If `vx` becomes 0 or less, the throw ends as **stalled**, without moving.
- After a step, test the straight line from the old to the new position. A line `x = X` is crossed when old `x < X ≤` new `x`. Find `y` there in proportion (linear interpolation).
- Check the barrier first: a `y` inside its range, ends included, blocks the pod. Then check the ring: it is a hit if `y` is within its tolerance, inclusive, and otherwise a miss. Last, `y < 0` means grounded.
- Each level gives 3 pods. A hit scores 100, plus 50 per unused pod, and starts the next level. Three failures lose. Clearing all levels wins. R restarts from level 1.
- Draw the pod between its last two step positions for smooth motion.
- Test mode accepts a list of `(vx,vy)` launches.

## Sample levels

| Level | Ring x | Ring y | Tolerance | Wind | Barrier |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | 5 | 1 | 0.5 | 0 | none |
| 2 | 9 | 3 | 1 | 0 | x=4, y 0 to 4 |
| 3 | 12 | 2 | 1 | -1 | none |

## Build and check

1. Launch `(2,4)` on level 1 and print each step: `(2,2)`, `(4,2)`, `(6,0)`. At `x=5`, `y=1`: hit. Halfway between steps 1 and 2, draw the pod at `(3,2)`. The result is the same at 30 or 144 frames per second.
2. Restart. On level 1, `(2,3)` misses with `y=-1.5`, then `(2,4)` hits: score 150. On level 2, `(3,4)` is blocked at `y=2`, `(5,7)` is blocked at exactly `y=4`, and `(2,6)` hits with `y=2`, the edge of the ring. Score 250.
3. On level 3, `(5,8)` stalls on step 5 at `(10,12)`. `(7,4)` hits with `y=1.5`. You win with score 400.
4. Restart. Launch `(3,3)`, `(2,3)` and `(1,1)` on level 1: miss, miss, grounded, and the game is lost with score 0. `vx=0` is refused without using a pod. Restart gives level 1 and 3 pods.

## Hints

- Keep physics apart from drawing; drawing must never change the pod's state.
- Show a faint trail of the last throw to help the player aim.

## Extra challenge

Add a moving ring whose position depends only on the step number.
