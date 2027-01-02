# 04. Playlist with Undo

Build a playlist editor that can move, add and remove songs, and take changes back. It helps someone arranging music without losing earlier work.

**Time:** about 7–10 hours

Before you start, you should know functions, objects or records, references (a value that points to another object) and stacks.

## What to build

- Store songs in your own doubly linked list: each song points to the previous and next one. A built-in map from song ID to node is allowed.
- Edits are `add ID` (at the end), `insert ID P` (becomes position P, from 1 to length+1), `remove ID` and `move ID P` (ends at position P, from 1 to length).
- Errors are `already there`, `not found` and `bad position`. Moving a song to where it is prints `no change`. Errors and `no change` leave the undo and redo history alone.
- `undo` and `redo` reverse or repeat edits. Keep only the last 5 edits for undo; drop the oldest. A new edit clears redo. With no history, print `nothing to undo` or `nothing to redo`.
- `play ID` marks a song. `next` and `prev` move the mark, printing `end` or `start` if they cannot. These are not edits.
- If the marked song leaves the list (by remove, undo or redo), mark the song that followed it, otherwise the one before, otherwise nothing. Undo and redo otherwise leave the mark alone.

## Sample script

Load `a b c d e f` as the starting list. Loading is not an edit.

```text
1  play c
2  add g
3  insert h 1
4  remove c
5  move g 2
6  remove c
7  add a
8  move h 1
9  undo
10 undo
11 undo
12 redo
13 redo
14 insert i 9
15 redo
16 insert i 8
17 play f
18 next
19 next
20 remove i
21 move f 1
22 add j
```

## Build and check

1. Run lines 1–8. Lines 6–8 print `not found`, `already there` and `no change`. The list is `h g a b d e f`, and `d` is marked.
2. Run lines 9–15. After line 11 the list is `a b c d e f g`. Line 14 is `bad position`, so line 15 still works. The list is again `h g a b d e f`, with `d` marked.
3. Run lines 16–22. Line 18 marks `i`, line 19 prints `end`, and line 20 marks `f`. The list is `f h g a b d e j`. Now undo six times: the sixth prints `nothing to undo`. The list is `h a b d e f g`, marked `f`. Then `add k`, and `redo` prints `nothing to redo`.
4. After every command, check that walking backwards gives the forward order reversed. Count each write to a next, previous, first or last pointer. With 100000 songs, removing the first, or undoing that, must take at most 6 writes. Compare with a plain array, which shifts 99999 songs to remove the first.

## Hints

- What must an undo record remember so that it need not search by position?
- Removing and reattaching one node can be reused by several commands.

## Extra challenge

Save the list, mark and history, and restore them after a restart.
