# 29. B-Tree Index

Build an index kept in a file that finds exam results by score or score range. Databases use this kind of tree to avoid reading every record.

**Time:** about 16–22 hours

Before you start, you should know binary files, recursion and searching a sorted list.

## What to build

- A key is `score:id`, with score 0–1000000 and id 1–999999999 (`bad key` otherwise). Keys sort by score, then id, so many students may share a score.
- A B-tree node holds sorted keys and, unless it is a leaf, one more child than keys. With minimum degree t, a node holds at most 2t−1 keys.
- Each node is one fixed-size page (block of the file). Page 0 stores t and the root page number. The first root is page 1. New pages take the next number. Load one page at a time.
- `add`: first search; an existing live key prints `exists` and changes nothing. Otherwise walk down from the root, splitting each full node before entering it. The middle key moves up, the left keys stay and the right keys go to a new page. A full root first gets a new root page, then the right page.
- `delete` only marks a key as deleted, or prints `not found`. Adding it again removes the mark. Marked keys are hidden but still count for splitting.
- `find score:id` and `range LOW HIGH` (scores, inclusive) print ids in key order, or `none`, then `pages=N`, the node pages this query visited. Skip any child that cannot hold a wanted key; ids start at 1, so nothing before `50:1` has score 50.
- `tree` prints nodes level by level. `rebuild` makes a new file by adding the live keys in ascending order.

## Sample commands

t = 2. Add these in order, left to right.

```text
50:1  70:2  30:3  70:4  10:5  90:6
50:7  60:8  80:9  20:10 70:11 40:12
```

## Build and check

1. After `70:4` the levels are `[50:1]` and `[30:3] [70:2,70:4]`. After all 12: `[20:10,50:1,70:4]` and `[10:5] [30:3,40:12] [50:7,60:8,70:2] [70:11,80:9,90:6]`.
2. `add 55:13` gives three levels: `[50:1]`, then `[20:10] [60:8,70:4]`, then `[10:5] [30:3,40:12] [50:7,55:13] [70:2] [70:11,80:9,90:6]`.
3. `range 50 70` prints ids 1,7,13,8,2,4,11 with `pages=5`. `range 75 100` prints 9,6 with `pages=3`. `range 45 45` is `none`. `find 70:4` reads 2 pages. Restart: same answers. `add 70:4` is `exists`.
4. Delete `70:2`, `10:5`, `90:6`: `range 70 100` prints 4,11,9. `rebuild` gives `[50:1]`, then `[30:3] [55:13,70:4]`, then `[20:10] [40:12] [50:7] [60:8] [70:11,80:9]`. In a new file with t=32, add `(i mod 100):i` for i from 1 to 10000. The tree has 3 levels, and `range 7 7` prints 100 ids: 7, 107 … 9907.

## Hints

- Write a checker for node sizes, key order and equal leaf depth. Run it after every `add`.
- Build splitting in memory first, then add the page file.

## Extra challenge

Remove keys for real, borrowing from or merging neighbouring nodes.
