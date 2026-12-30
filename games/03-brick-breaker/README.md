# 03. Brick Breaker

Build a game where a ball and paddle knock out a wall of bricks. It gives players a short, skill-based challenge.

**Time:** about 8–12 hours

Before you start, you should know how to draw rectangles, hold game state, and read keys that are held down.

## What to build

- The field is 160 units wide and 200 high; `y` grows downwards. The game runs 60 ticks (fixed steps) per second at any frame rate.
- The paddle is 32 wide at `y = 180`. Each tick, Left or Right moves it 4 units, within the field. Move it before the ball.
- The ball is a point. Each tick add `vx` to `x` and `vy` to `y`. If `x < 0`, use `-x`; if `x > 160`, use `320 - x`; and reverse `vx`. If `y < 0`, use `-y` and reverse `vy`.
- Then, if the point is in a brick (`left ≤ x < left+20`, `top ≤ y < top+8`), hit it once and reverse `vy`.
- Then, if `y` crossed from below 180 to 180 or more and `left ≤ x ≤ left+32`, set `y = 360 - y` and make `vy = -3`. With `d = x - left`, set `vx` to -2 for `d` 0–7, -1 for 8–15, 1 for 16–23, and 2 for 24–32.
- When `y > 200`, lose one of three lives. The ball rides the paddle's middle until Space launches it from `y = 179` with velocity `(1,-3)`. No lives means game over. No bricks means level cleared.
- Test mode starts paused, and **Step** runs one tick.

## Sample level

Each row has eight bricks, at `left` = 0, 20, … 140.

| Row | Top | Hits needed | Points when destroyed |
| :--- | ---: | ---: | ---: |
| 1 | 24 | 2 | 20 |
| 2 | 32 | 1 | 10 |
| 3 | 40 | 1 | 10 |

Main test start: paddle `left = 64`, ball `(50,60)`, velocity `(2,-3)`.

## Build and check

1. Load the main test: 24 bricks. Step 5: the ball is at `(60,45)`, row 3's fourth brick is gone, score 10. Without moving the paddle, continue to tick 57: `y = 201`, lives 2.
2. Start a fresh level with ball `(10,20)`, velocity `(0,3)`. Tick 2 damages row 1's first brick; score 0. Tick 19 destroys it; score 20.
3. Restart the main test. Hold Right for ticks 1–16 only, so `left = 128`. At tick 50 the ball is at `(150,180)` with velocity `(1,-3)`. At tick 95 row 3's seventh brick is destroyed; score 20.
4. Load the main test with only row 3's fourth brick: tick 5 clears the level. Lose all three lives and confirm game over. Draw only 20 times a second and check that the game still runs 60 ticks per second.

## Hints

- Remember the ball's old `y` before moving it.
- Store remaining hits in each brick and color it from that number.

## Extra challenge

Add a falling bonus that makes the paddle wider for a fixed number of ticks.
