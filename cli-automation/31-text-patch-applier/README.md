# 31. Text Patch Applier

Build a tool that applies a patch (a text file listing line changes) to other files, even after lines have moved. It helps people share small fixes safely.

**Time:** about 10–15 hours

Before you start, you should know how to read files line by line while keeping their line endings, and list slicing.

## What to build

- `tpatch PATCH FOLDER [--reverse]`. A file section starts `--- a/PATH` and `+++ b/PATH`; `/dev/null` as the old path means a new file, which must not exist yet.
- A hunk (one change) starts `@@ -a,b +c,d @@`: old start and line count, then new. Its lines start with a space (keep), `-` (remove) or `+` (add). Wrong counts are `bad hunk at line N`, the `@@` line of the patch.
- The space and `-` lines must all match the file exactly, ignoring line endings. Let `p` be `a` plus the previous hunk's offset (0 at first). Try `p`, `p−1`, `p+1`, `p−2`, `p+2` and so on, only after the previous hunk. Offset is the found line minus `a`. If `b` is 0, add the new lines after line `p`.
- `--reverse` swaps old and new; reversing a new file deletes it if its contents still match.
- Apply all or nothing: check every hunk in every file before writing, then use temporary files and renames.
- Kept lines keep their endings; added lines copy the first line's ending. A new file uses LF. Keep a missing final newline.
- Print `patched PATH (offsets N, N)`, `created PATH` or `deleted PATH`. Failure prints `hunk N of PATH does not match`.
- Refuse paths leaving `FOLDER`. Exit with 0 on success, 1 for a mismatch or unsafe path, 2 for bad usage or a bad patch.

## Sample files

`list.txt`, one word per line, with a final LF: apple, bread, cheese, dates, eggs, flour, grapes, honey, ice, jam, kale, lemon.

`change.patch` (kept lines start with one space):

```diff
--- a/list.txt
+++ b/list.txt
@@ -2,3 +2,4 @@
 bread
-cheese
+cream
+curd
 dates
@@ -9,3 +10,2 @@
 ice
-jam
 kale
--- /dev/null
+++ b/extra.txt
@@ -0,0 +1,2 @@
+mint
+nuts
```

`dup.txt` holds tea, cold, milk, sugar, tea, cold. `tie.patch`:

```diff
--- a/dup.txt
+++ b/dup.txt
@@ -3,2 +3,2 @@
 tea
-cold
+hot
```

## Build and check

1. Apply `change.patch`: offsets `0, 0`. `list.txt` is apple, bread, cream, curd, dates, eggs, flour, grapes, honey, ice, kale, lemon, and `extra.txt` has two lines. Applying again fails on hunk 1. `--reverse` restores the original and deletes `extra.txt`.
2. Add two new lines at the top of `list.txt`: offsets `2, 2`. Apply `tie.patch`: offset `-2`, changing only the first `cold`.
3. From fresh files, change `kale` to `Kale`: hunk 2 fails. `list.txt` is unchanged byte for byte and no `extra.txt` appears.
4. A CRLF `list.txt` stays CRLF, including `cream`. Without a final newline it still has none. Change `+2,4` to `+2,5`: `bad hunk at line 3`. A `+++ b/../out.txt` path is refused.

## Hints

- Parse the whole patch into objects before opening any file.
- Build each new file in memory from the old lines and the found positions.

## Extra challenge

Support the `\ No newline at end of file` marker.
