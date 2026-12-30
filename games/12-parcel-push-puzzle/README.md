# 12. Parcel Push Puzzle

Build a warehouse puzzle where the player pushes parcels onto loading pads without getting them stuck. It gives players a calm planning challenge, with undo for mistakes.

**Time:** about 7–11 hours

Before you start, you should know grid coordinates, two-dimensional lists and key input.

## What to build

- Load a level from text. `#` wall, `.` floor, `P` player, `B` parcel, `G` pad, `X` parcel on a pad, `Q` player on a pad. A cell is `(x,y)`, counted from `(0,0)` at the top left.
- Arrow keys move one cell. Walking into a parcel pushes it if the cell behind it is floor or a free pad. Walls and two parcels in a row block the move.
- A successful move adds 1 to the move count. A blocked move changes nothing and is not saved for undo.
- Win when every parcel is on a pad. Lose as **stuck** when a parcel off a pad has a wall on its left or right and also a wall above or below. Lose as **out of moves** when the count reaches the level limit without a win.
- After a win or loss, moves are ignored. Z undoes one move, including after a win or loss, and restores the pieces, count and status. It also adds 1 to an "undos used" counter.
- R restarts the level and sets both counters to 0.
- Test mode reads a string of `U D L R` (moves), `Z` (undo) and `K` (restart).

## Sample levels

Level 1, limit 14:

```text
########
#P.....#
#.B..G.#
#.B..G.#
########
```

Level 2, limit 3:

```text
#######
#..G..#
#..B..#
#GBP..#
#.....#
#######
```

## Build and check

1. Load and draw Level 1. `U` is blocked, count 0. `R` moves the player to `(2,1)`. Then `D` is blocked by two parcels: position unchanged, count 1.
2. Restart. `DRRR` puts a parcel on `(5,2)`, player `(4,2)`, count 4. `LLLDRRR` wins at count 11, and another `L` does nothing. `Z` gives count 10, playing, player `(3,3)`, parcel `(4,3)`, undos 1. `R` wins again at count 11.
3. Restart. `DDRRRR` pushes a parcel to `(6,3)`: stuck, count 6. `L` does nothing. `Z` gives count 5, playing, player `(4,3)`, parcel `(5,3)`.
4. Load Level 2. `UDL` wins on move 3, exactly at the limit, so it is a win. Restart. `RLL` is lost as out of moves with only one pad filled. `Z` gives count 2, playing, player `(3,3)`, parcel `(2,3)`.

## Hints

- Keep walls and pads in one layer that never changes. Keep the player and parcels separately.
- For each move, remember where the player and any pushed parcel were before it.
- Check for a win before the two loss rules.

## Extra challenge

Design a third level with inner walls, and record the best move count for each level.
