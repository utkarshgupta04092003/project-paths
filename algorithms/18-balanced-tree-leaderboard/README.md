# 18. Balanced Tree Leaderboard

Build a game leaderboard that stays fast while players join, leave and improve. It helps players see their exact position at any moment.

**Time:** about 14–20 hours

Before you start, you should know binary search trees (smaller items to the left, larger to the right) and recursion.

## What to build

- `add NAME SCORE`, `set NAME SCORE` and `remove NAME`. Scores are whole numbers from 0. Print `already exists` or `no such player` when needed.
- Order players by higher score. Between equal scores, whoever reached that score first is ahead. `set` to the same score changes nothing; a new score puts the player behind everyone already on it.
- `rank NAME` gives the position from 1. `kth K` gives the player at position K, or `none`. `top N` lists the first N.
- `count LO HI` counts scores from LO to HI inclusive. LO above HI prints `bad range`.
- Build your own self-balancing tree, such as AVL or red-black (they rearrange nodes to stay short). Store subtree sizes. Tree height must be at most 2 × log2(players + 1), and `rank` and `kth` visit at most that many nodes.

## Sample commands

```text
add asha 50    add bo 70      add cy 60      add dee 70
add eli 40     add fay 90     add gus 60     add hana 80
add ivo 30     add jun 70     add kim 20     add lev 60
```

Run them left to right, line by line.

## Build and check

1. Write the slow version with a sorted list. `top 3` is `fay, hana, bo`. `rank jun` is 5, `kth 6` is `cy`, `count 60 70` is 6, `rank kim` is 12, `kth 13` is `none` and `rank zed` is `no such player`.
2. Continue with `set bo 70`, `set cy 70`, `set dee 65`, `set dee 70`, `set kim 95`, `remove hana`, `add hana 70`, `add bo 10`, `remove zed`. The last two print errors. `top 4` is `kim, fay, bo, jun`. `rank bo` is 3, `rank dee` is 6, `kth 7` is `hana`, `count 70 70` is 5, `count 60 60` is 2 and `count 80 70` is `bad range`.
3. Build the tree. After every command, check order, sizes and balance. Compare its output with the slow version over 10000 random commands using only 50 names and 10 scores, so ties are common.
4. On an empty board, add `p000001` to `p100000` in order, each with its number as score. `kth 1` is `p100000`, `rank p000001` is 100000 and height is at most 33. Remove every odd-numbered player. Now `rank p000002` is 50000, `count 1 1000` is 500 and height is at most 31.

## Hints

- A rotation (moving a child above its parent) changes two subtree sizes. Which, and in what order?
- What must the tree compare, besides the score?

## Extra challenge

Add `around NAME N`, showing N players above and below, without walking the whole tree.
