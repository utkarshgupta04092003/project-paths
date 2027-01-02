# 07. Paint Bucket Tool

Build the "fill" tool of a paint program for pictures made of text characters. It also counts islands, which helps someone study a small map.

**Time:** about 5–8 hours

Before you start, you should know functions, lists of lists and queues (first item added is first removed).

## What to build

- Load a rectangle of characters. Rows and columns start at 1. Reject rows of different lengths. An empty file is an empty picture.
- A region is a set of equal characters joined up, down, left or right. Use breadth-first search: visit the start, then its neighbours, then theirs. Write the queue yourself and do not use recursion.
- `fill R C X` changes the region at R, C to character X and prints how many cells changed and the largest number of steps from the start. Filling with the same character prints `0 changed`. A position outside prints `outside`.
- `count X` counts regions of X and prints their sizes, largest first.
- `largest X` prints the size and first cell (smallest row, then column) of the largest region. Ties use the earlier first cell. If the picture has no X, print `none`.
- `count8 X` counts regions when diagonal neighbours also join.

## Sample picture

`#` is land and `.` is water.

```text
##....#.....
##...##..##.
.....#...##.
..#.........
.#.#..####..
..#...#..#..
......#..#.#
###...####..
```

## Build and check

1. Load the picture and count. `count #` gives 10 regions, with 32 cells in total. `count .` gives 3 regions of sizes 59, 4 and 1. `largest #` is 12, first cell row 5, column 7. `count8 #` is 7.
2. Add `fill`, in this order: `fill 6 8 o` changes 4 cells; `fill 5 3 o` changes 1; `fill 4 3 +` changes 1; `fill 1 1 #` changes 0.
3. `fill 5 7 @` changes 12 cells, and the farthest is 6 steps away. `fill 4 1 ~` changes 59. `fill 9 1 x` and `fill 0 1 x` are `outside`.
4. Count queue additions: each filled cell is added exactly once. Write a slow fill that marks the start, then makes passes left to right over the whole picture, marking matching neighbours at once, until a pass marks nothing. Use one row of 1000 dots, starting at column 1000. The slow version visits 1000000 cells; yours adds 1000. Finally fill a 1000 × 1000 picture of dots from row 1, column 1: 1000000 cells change, the farthest is 1998 steps, and there is no crash.

## Hints

- Mark a cell when it joins the queue, not when it leaves.
- Removing from the front of some lists moves every item. An index for the front avoids that.

## Extra challenge

Add `undo`, storing only the cells each fill changed.
