# 31. Slingshot Target Lab

Build a slingshot game where fast stones break paper-thin targets and bounce off walls. It teaches game makers why checking only where a stone stops misses hits.

**Time:** about 13–19 hours

Before you start, you should know coordinates, velocity (speed with direction) and proportion along a straight line.

## What to build

- The sling is at `(0,4)`; `y` grows upward. Drag to set a pull `(px,py)`. Velocity is `(-px,-py)`, each part limited to -12…12. A zero pull is refused.
- Each step, first subtract 2 from vertical velocity, then travel in a straight line for one step.
- Find what is met along that line, earliest first. A **target** is a thin upright line: break it once and continue. A **wall** reverses horizontal velocity; travel the rest of the step in the new direction. A line that starts on the wall does not meet it again. The ground `y = 0` ends the throw there.
- After a bounce, check the rest of the path too. Range ends count as hits; allow 0.000001 beyond each end for rounding.
- A level gives 3 throws. Broken targets stay broken. Breaking all required targets wins: add 2 points per unused throw. Running out loses. A throw stops when the level is won.
- Normal targets score 1; the bonus target scores 5 and is not required.
- Animate between step positions, and offer an event log and Restart.

## Sample level

| Object | x | y range | Type |
| :--- | ---: | ---: | ---: |
| P | 5 | 6–10 | required |
| R | 9 | 2–8 | required |
| Q | 14 | 9–11 | required |
| S | 18 | 9–10 | required |
| Wall | 20 | 0–20 | wall |
| U | 22 | 0–20 | bonus |

## Build and check

1. Pull `(-8,-6)`. Step ends are `(8,8)`, `(16,10)`, `(16,10)`, `(8,8)`, `(0,4)`, and it lands near `x = -5.33`. It breaks P, Q, then S. It passes just above R at `y = 8.25`. U, behind the wall, survives.
2. Then pull `(-5,-2)`. It breaks R at `y = 2.4` and wins: score 6. Restart and throw this first: it breaks only R and lands at `x = 12.5`, before reaching Q's `x`.
3. Restart. Pull `(-20,-6)`, limited to velocity `(12,6)`. It breaks R, then S at `y = 9`, bounces, breaks Q, then P at `y = 10`. It wins at once with score 8.
4. Replay step 3 at two frame rates: the logs match. A zero pull uses no throw. Three pulls of `(5,0)` lose with score 0.

## Hints

- For each object, compute the fraction of the step at which you reach it.
- Handle one earliest event, shorten the remaining time, then search again.

## Extra challenge

Show a dotted preview of the first three steps without breaking anything.
