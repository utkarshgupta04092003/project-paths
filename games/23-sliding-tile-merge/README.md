# 23. Sliding Tile Merge

Build a puzzle where sliding numbered stones across a board joins equal pairs into stronger ones. It gives players a short planning game with fixed rocks in the way.

**Time:** about 7–11 hours

Before you start, you should know two-dimensional lists, loops and keyboard input.

## What to build

- The board is 4 by 4. A cell is empty (`.`), a fixed rock (`#`) or a tile with a level from 1 to 5.
- An arrow key slides every tile as far as it can that way. Tiles never pass through rocks, so each stretch between rocks or edges is handled alone.
- Two equal tiles that meet become one tile of the next level. Pairs are matched starting from the side you slide towards. A new tile cannot merge again in the same move.
- Each merge scores 10 times the new level.
- A move that changes nothing is refused. It adds no tile.
- After each accepted move, one new tile appears. Normal play puts a level 1 tile in a random empty cell. Test mode takes the next level from a queue and puts it in the first empty cell, reading rows from the top, left to right. An empty queue adds nothing.
- Creating a level 5 tile wins. If no arrow would change the board, the game is lost. After either, only Restart works.
- Save the board, score and queue after each move, and restore them after reopening.

## Sample board

Queue: `1, 1, 2, 1`

```text
1 1 1 .
2 . 2 2
1 # 1 1
3 3 . 3
```

## Build and check

1. Write the slide for one stretch. `1 1 1 .` slid Left is `2 1 . .`, and slid Right is `. . 1 2`. Load the sample and press Left. The score is 110, and after the new tile the rows are `2 1 1 .`, `3 2 . .`, `1 # 2 .`, `4 3 . .`.
2. Press Left twice more. After the first, row 1 is `2 2 1 .` (not `3`) and the score is 130. After the second, row 1 is `3 1 2 .` and the score is 160.
3. Press Up. The score is 230 and the rows are `4 1 3 1`, `1 2 . .`, `4 # . .`, `. 3 . .`. The tile in column 2, row 4 does not cross the rock. Press Up again: refused. Press Right: rows 2 and 4 become `. . 1 2` and `. . . 3`, the score stays 230 and no tile appears.
4. Load `4 4 . .` on an otherwise empty board and press Left: a level 5 tile, 50 points, a win. Load rows `1 2 1 2`, `2 1 2 1`, `1 2 1 2`, `2 1 2 1`: the game is lost at once. Reopen after step 2 and repeat step 3 for the same result.

## Hints

- Write one function that slides a short list towards its start. Reverse or turn the board to reuse it for all four arrows.
- Compare the board before and after to find refused moves.

## Extra challenge

Animate each tile from its old cell to its new cell without delaying the rules.
