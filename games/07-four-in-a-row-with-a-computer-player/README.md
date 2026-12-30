# 07. Four in a Row with a Computer Player

Build a disc-dropping board game with a computer opponent that looks ahead. It gives a solo player someone to practise against.

**Time:** about 14–20 hours

Before you start, you should know how to use two-dimensional grids and write a recursive function (one that calls itself).

## What to build

- The board has columns 1–7 and six rows. X moves first. A disc falls to the lowest empty cell. Reject a full column without changing turns.
- Four in a row across, up, or diagonally wins. Highlight the line. A full board with no winner is a draw. No moves follow the end.
- Offer two-player mode and play against the computer as X or O. Ignore input while it thinks.
- The computer uses minimax (try each move, assume the best reply) to four plies. A ply is one disc.
- Score a win at ply `p` as `100-p` for the computer, or `-(100-p)` for the opponent. Stop that branch. A draw or the depth limit scores 0.
- The opponent picks the lowest score, the computer the highest. Break the computer's ties in column order 4, 3, 5, 2, 6, 1, 7.
- Undo removes one move in two-player mode, or back to your previous turn against the computer. With none to undo, do nothing.
- Test mode loads a position, then lets you choose who is human.

## Sample positions

Move lists give columns in order, starting with X.

| Name | Moves |
| :--- | ---: |
| Win now | 1,1,2,2,3,3 |
| Block | 4,1,4,2,4 |
| Trap | 3,3,4,4 |
| Diagonal | 1,2,2,3,3,4,3,4,4,7,4 |

Draw board, shown top row first (`.` is empty, O moves next):

```text
XXOOXX.
OOXXOOX
XXOOXXO
OOXXOOX
XXOOXXO
OOXXOOX
```

## Build and check

1. In two-player mode, enter Diagonal. X wins only on the eleventh disc. Undo, and play continues. Load the draw board and play column 7: draw.
2. From an empty board, let the computer move. It chooses 4. A counter shows 2,800 positions tried below the start (7 + 49 + 343 + 2,401), without pruning (skipping branches).
3. Load Win now with the computer as X: it plays 4 and wins. Load Block with it as O: it plays 4.
4. Load Trap with it as X: it plays 5. Play O in column 2. It plays 6 and wins. Play column 1 six times in a new two-player game, then try a seventh: rejected, same turn.

## Hints

- Check only lines through the newest disc.
- After trying a move in search, take it back before trying the next.
- Return a score from the search; choose the column outside it.

## Extra challenge

Add alpha-beta pruning. It must choose the same columns while trying fewer positions.
