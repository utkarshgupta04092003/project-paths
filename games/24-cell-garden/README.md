# 24. Cell Garden

Build a toy garden where every square follows simple growth rules, and all squares change at the same moment. It lets curious players paint a garden and watch waves, deaths and repeating patterns.

**Time:** about 8–12 hours

Before you start, you should know two-dimensional lists, copying data and a timed loop.

## What to build

- A cell is empty `.`, sprout `s`, bloom `B`, withered `w`, rock `#` or spring `*`.
- One **tick** (one step of time) computes the whole next board from the current one. Neighbours are up, down, left and right.
- An empty cell becomes a sprout if exactly 1 or 2 neighbours are blooms or springs. With 0, 3 or 4 it stays empty.
- A sprout becomes a bloom. A bloom withers. A withered cell becomes empty. Rocks and springs never change.
- A **wrap** switch joins the left edge to the right edge and top to bottom. With it off, nothing exists beyond the edges.
- While paused, click to paint any cell type. Step runs one tick; Play runs several per second. Painting starts a new history at tick 0.
- Stop Play when the new board equals an earlier one, and show both tick numbers and the **period** (ticks between them).
- Save and load boards as rows of these symbols. Reject unknown symbols or uneven rows, and keep the current board.

## Sample garden

```text
. . . . .
. . # . .
. B . . .
. . . . .
. . . . .
```

## Build and check

Positions are `(column,row)`, starting at `(0,0)` in the top left.

1. Load the sample, wrap off. Tick 1 has sprouts at `(1,1)`, `(0,2)`, `(2,2)`, `(1,3)` and a withered cell at `(1,2)`.
2. Run to tick 3. At tick 2 the four sprouts are blooms. At tick 3, `(1,2)` stays empty because it had four bloom neighbours. The rows are `.s...`, `sw#..`, `w.ws.`, `sws..`, `.s...`.
3. Run to tick 5. The rows are `sws..`, `ws#s.`, `s.sws`, `w.ws.`, `sws..`: ten sprouts and six withered cells.
4. With wrap still off, load one row, `*..`, and press Play. It stops at tick 6, which equals tick 2 (`*B.`), with period 4. Load a 5 by 5 board with one bloom at `(0,0)`. One tick gives 2 sprouts with wrap off and 4 with wrap on. An empty board stops at tick 1 with period 1.

## Hints

- Never write into the board you are still reading.
- Turn each board into one string so you can remember which ticks produced it.

## Extra challenge

Add a history slider that shows how many blooms existed at every tick.
