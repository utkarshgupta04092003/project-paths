# 04. Falling Blocks

Build a puzzle where four-cell pieces drop into a well and full rows vanish. It gives a player practice at planning under time pressure.

**Time:** about 10–15 hours

Before you start, you should know how to use two-dimensional grids, run a timed loop, and test one change before applying it.

## What to build

- The well has columns 0–9 (left to right) and rows 0–19 (top to bottom).
- Left and Right move a piece. Up rotates it clockwise. Down moves it one row. Space drops it and locks it at once.
- Refuse any move or rotation that puts a cell outside the well or on a block.
- A tick (one fall step) happens every 500 milliseconds at any frame rate. The piece falls one row, or locks if it cannot.
- After locking, remove all full rows together and move higher blocks down. One to four rows score 100, 300, 500, or 800.
- A new piece appears with its box's top-left at column 3, row 0 (column 4 for O). If it overlaps a block, the game ends and input does nothing until restart.
- Normal play picks random pieces and shows the next one. Test mode uses a fixed queue, and only **Step** runs ticks.

## Sample pieces

Cells are `(column,row)` inside each box. To rotate in a box of size `n`, change each `(c,r)` to `(n-1-r, c)`. O does not change.

| Piece | Box | Cells |
| :--- | ---: | ---: |
| I | 4 | (0,1) (1,1) (2,1) (3,1) |
| O | 2 | (0,0) (1,0) (0,1) (1,1) |
| T | 3 | (1,0) (0,1) (1,1) (2,1) |
| S | 3 | (1,0) (2,0) (0,1) (1,1) |
| Z | 3 | (0,0) (1,0) (1,1) (2,1) |
| J | 3 | (0,0) (0,1) (1,1) (2,1) |
| L | 3 | (2,0) (0,1) (1,1) (2,1) |

**Layout A:** fill row 15 at columns 0–1 and rows 16–19 at columns 0–8. Queue: I, O, T, I, O.

**Layout B:** fill rows 2–19 at columns 4–5. Queue: O, O.

## Build and check

1. Load A. Press Up once, then Right four times: I stands in column 9. A fifth Right is refused. Press Space: four rows clear, score 800. Only `(0,19)` and `(1,19)` remain.
2. For O, press Left four times, then Space. It fills columns 0–1 on rows 17–18.
3. For T, press Up: cells are `(4,0)`, `(4,1)`, `(5,1)`, `(4,2)`. Press Up three more times to restore it. Step 18 times: it touches the floor but is not locked. Step again: I appears. Press Up, Right four times, then Up: the last rotation is refused. Press Space: I fills column 9 on rows 16–19; score stays 800.
4. Load B. Step once: the first O locks, the next overlaps, and the game ends. Restart a normal game: empty well, score 0.

## Hints

- Write one function that asks, "Would these cells fit?"
- Build the new board from rows that are not full.

## Extra challenge

Let the player hold one piece and swap it back once per turn.
