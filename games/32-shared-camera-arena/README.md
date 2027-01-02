# 32. Shared Camera Arena

Build a two-player lantern hunt on one screen, with a camera that zooms out and then splits in two. It helps friends play together while exploring separately.

**Time:** about 13–18 hours

Before you start, you should know world coordinates (positions in the game map), screen coordinates and a game loop.

## What to build

- The world is 240 by 120; `y` grows downward. The window is 800 by 480 pixels. Players A and B move 5 units per tick with separate keys and cannot leave the world.
- Wanted view width is the largest of: 100, `|dx| + 20`, and `(|dy| + 20) × 5 ÷ 3`. Here `dx` and `dy` are the distances between players. Height is width × 0.6.
- A **shared** view centres on the midpoint. Every view is shifted, if needed, to stay inside the world.
- Split when wanted width is over 160. Join again only when it is 140 or less.
- Split views are 50 by 60 units, each 400 by 480 pixels, centred on one player. The player with smaller `x` is on the left; a tie puts A left.
- In split view, each side shows an arrow towards the other player.
- The players collect five lanterns by touching them (within 3 units). Both views show the same world. Restart resets it.
- Test mode sets positions and prints mode, view centres and player pixels, rounded to whole numbers.

## Sample positions

Apply rows in order, starting in shared mode.

| Row | A | B |
| :--- | ---: | ---: |
| 1 | (10,60) | (80,60) |
| 2 | (40,30) | (160,90) |
| 3 | (30,60) | (170,60) |
| 4 | (30,60) | (171,60) |
| 5 | (40,60) | (170,60) |
| 6 | (50,60) | (170,60) |
| 7 | (100,10) | (100,100) |

## Build and check

1. Row 1: shared, width 100, centre `(50,60)`, not `(45,60)`. Pixels: A `(80,240)`, B `(640,240)`.
2. Row 2: shared, width 140, centre `(100,60)`, A at pixel `(57,69)`. Row 3: width 160, still shared.
3. Rows 4 and 5 are split (widths 161 and 150). Row 6 joins at 140, centre `(110,60)`. Row 7 splits: centres `(100,30)` and `(100,90)`; A is at pixel `(200,80)` and B at `(600,320)`.
4. Start A at `(100,60)` and B at `(110,60)`. A holds left and B right. After 13 ticks the view is shared; tick 14 splits it. Then both reverse: ticks 1 and 2 stay split, and tick 3 joins.

## Hints

- Write one function from world to pixels that receives a view, and reuse it for both halves.
- The split flag depends on its previous value.

## Extra challenge

Make the divider turn to match the direction between the players.
