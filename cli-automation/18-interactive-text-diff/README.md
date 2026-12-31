# 18. Interactive Text Diff

Build a tool that shows how two text files differ and lets you accept changes one group at a time. It helps a writer merge an edited draft safely.

**Time:** about 12–17 hours

Before you start, you should know lists, two-dimensional tables, and dynamic programming (solving a big problem from saved answers to smaller ones).

## What to build

- `tdiff OLD NEW [--context N]` compares UTF-8 files line by line. Ignore CR before LF and whether the last line has a line break.
- Find the fewest deletions and insertions. Keep equal lines. Otherwise, delete the old line if that still gives a shortest result; if not, insert the new line. Write this choice yourself.
- A hunk is a change group with `N` unchanged lines on each side (default 1). Join groups separated by `2N` unchanged lines or fewer.
- Start each with `@@ -a,b +c,d @@`: first old line and line count, then the same for new. If a count is 0, its start is the number of lines before that point. Prefix lines with a space, `-` or `+`.
- `--review --out FILE` shows each hunk and asks `y/n/q`. `y` takes the new lines, `n` keeps the old; repeat the question for anything else. `q` or end of input writes nothing. Write LF after every line. Never overwrite an existing file.
- Without review, exit with 0 for no differences and 1 for differences. Review exits with 0 after saving and 3 after quitting. Bad usage, missing or non-UTF-8 input, or an existing output exits with 2, printing no diff.

## Sample files

One word per line:

| File | Lines in order |
| :--- | :--- |
| `old.txt` | oak, ash, birch, pine, fir, yew, lime, plum, fig, date, kiwi |
| `new.txt` | oak, elm, birch, pine, cedar, yew, lime, plum, date, fig, kiwi, sloe |

## Build and check

1. Compare `old.txt` with itself, then with a CRLF copy: no output, exit code 0.
2. Compare old with new. Expect exit code 1 and two hunks (spaces mark context):

   ```diff
   @@ -1,6 +1,6 @@
    oak
   -ash
   +elm
    birch
    pine
   -fir
   +cedar
    yew
   @@ -8,4 +8,5 @@
    plum
   -fig
    date
   +fig
    kiwi
   +sloe
   ```

3. With `--context 0` there are five hunks; the third is `@@ -9,1 +8,0 @@` and the last `@@ -11,0 +12,1 @@`. With `--context 2` there is one: `@@ -1,11 +1,12 @@`.
4. Review with `y`, then `n`: the saved words are oak, elm, birch, pine, cedar, yew, lime, plum, fig, date, kiwi. A new run with `n`, `y` gives oak, ash, birch, pine, fir, yew, lime, plum, date, fig, kiwi, sloe. Answering `q` creates no file. An empty file compared with a two-line file has header `@@ -0,0 +1,2 @@`. A missing input exits with 2.

## Hints

- Fill a table of common-line counts from the ends of the files.
- Produce a list of keep, delete and insert steps before grouping.

## Extra challenge

Add an option that ignores extra spaces while still showing the original text.
