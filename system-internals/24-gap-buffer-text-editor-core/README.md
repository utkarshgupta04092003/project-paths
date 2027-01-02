# 24. Gap Buffer Text Editor Core

Build the part of a text editor that stores text and handles the cursor. It shows why typing in the middle of a large file can be fast.

**Time:** about 9–13 hours

Before you start, you should know arrays, copying items between positions, and stacks.

## What to build

- Store text in one array with a gap (a block of empty slots) at the cursor. Capacity starts at 8. If an insert is longer than the gap, first double the capacity until it fits. Growing keeps the gap at the cursor.
- `i TEXT` inserts at the cursor. Text is lowercase letters and `/`, which means a new line. `bs N` deletes up to N characters before the cursor; `del N` up to N after it.
- `go P` puts P characters before the cursor (`bad position` outside 0 to the length). Moving the gap copies each crossed character to its other side. Count these copies in `moved`; do not count copies made by growing.
- `up` and `down` keep a wanted column: go to the next line in that direction, at that column or the line end if shorter. Every other command except `show`, `dump` and `where` sets the wanted column to the current one. On the first or last line, nothing moves.
- `undo` reverses the latest `i`, `bs` or `del` not yet undone. First `go` to where the cursor was right after that edit. Then remove the inserted text, or put deleted text back on the side of the cursor it came from. An edit that changed nothing is not recorded. With nothing to undo, print `nothing`.
- `show` prints the text with `|` at the cursor. `dump` prints the array with `_` for each gap slot. `where` prints `line:column` (lines from 1, columns from 0).

## Sample commands

```text
i hello/hi/world
up
up
i s
down
down
i /bye
go 6
del 4
undo
bs 20
undo
undo
undo
undo
undo
```

## Build and check

1. Run lines 1–3. `where` is `1:5`, `dump` is `hello__/hi/world`, capacity is 16 and `moved` is 9.
2. Run lines 4–6. After line 4, `dump` is `hellos_/hi/world`. Lines 5 and 6 reach `2:2` and then `3:5`; `moved` is 18.
3. Run lines 7–9. Capacity is 32. After `go 6`, `moved` is 31. After `del 4`, `show` is `hellos|world/bye`.
4. Run lines 10–16. `show` gives, in order: `hellos|/hi/world/bye`, `|/hi/world/bye`, `hellos|/hi/world/bye`, `hellos/hi/world|`, `hello|/hi/world`, `|`, and the last line prints `nothing`. `moved` ends at 62. In a new editor, type `a` 100000 times: capacity is 131072 and `moved` is 0. Then `go 0` and type `x` 1000 times: `moved` is 100000.

## Hints

- The text position and the array position differ only after the gap.
- An undo record needs the kind of edit, its text and one cursor position.

## Extra challenge

Add `redo`. Decide what happens to it after a new edit.
