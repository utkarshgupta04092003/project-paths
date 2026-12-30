# 11. Starlight Signal Puzzle

Build a logic game where the player places five coloured signals in five observatory towers so that every clue is true. It suits anyone who likes short brain teasers.

**Time:** about 5–8 hours

Before you start, you should know how to use lists, write true-or-false functions, and handle clicks or key presses.

## What to build

- Towers are numbered 1–5 from left to right. Each holds one signal: R, B, G, W or V. A signal can be used once.
- Click a tower, then press R, B, G, W or V to place a signal, or Delete to clear it. A new letter replaces the old one. Reject a letter already used on another tower.
- Show each clue as **pass**, **fail** or **waiting**. A clue is waiting while any signal it names is not on the board.
- The player has 3 lamps. **Check** (Enter) on a board with empty towers says "incomplete" and costs nothing. A full board with a failed clue costs one lamp. Checking the same board as the last check costs nothing.
- All clues passing on Check wins, with a score equal to the lamps left. No lamps means losing. After either, only Restart works. It clears the board and restores 3 lamps.
- Before a level starts, try all 120 orders of the signals. Refuse the level unless exactly one passes every clue.
- Test mode accepts a board as a 5-letter string, tower 1 first, with `-` for empty.

## Sample levels

"Directly left" means in the tower just before. "Left of" means anywhere before. "Next to" means a neighbour on either side.

```text
Level 1
C1 W is at tower 1 or 5
C2 B is directly left of G
C3 V is left of R
C4 R is next to V
C5 B is at tower 2 or 4
C6 G is not at tower 1 or 5

Level 2
D1 B is at tower 5
D2 G is directly left of V
D3 W is left of R
D4 R is next to B
D5 W is next to R
```

## Build and check

1. Write the solution counter. C2 alone gives 24 orders. C1–C3 give 6, C1–C4 give 4, C1–C5 give 2, and C1–C6 give only `WBGVR`. Adding "R is at tower 1" to Level 1 gives 0, so the level is refused.
2. Add the board and clue display. With `WB---`, C1 and C5 pass and the other four are waiting. Placing W on tower 3 is rejected. Check says "incomplete" and leaves 3 lamps.
3. Check `RWBGV`: C1, C3, C4 and C5 fail, lamps 2. Check `WVRBG`: only C6 fails, lamps 1. Check `WVRBG` again: lamps stay 1. Check `WBGVR`: win with score 1. Further edits are ignored.
4. Restart. Check `BGVRW` (only C5 fails), `WVRBG`, then `RWBGV`: the game is lost. Restart, start Level 2 and check `WGVRB`: only D5 fails. Check `GVWRB`: win with score 2.

## Hints

- Give each clue its own small function, and use the same functions for the counter and the game.
- Build the 120 orders by choosing tower 1, then tower 2 from what is left, and so on.

## Extra challenge

Write a level generator that adds random true clues until only one order remains.
