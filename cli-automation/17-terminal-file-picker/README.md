# 17. Terminal File Picker

Build a keyboard-driven screen for choosing a file, which other scripts can call. It saves people from typing long paths.

**Time:** about 11–15 hours

Before you start, you should know how to list folders, read single key presses (a terminal library is fine), and tell standard output (results) from standard error (messages).

## What to build

- `pick ROOT` shows the current folder as `[.]` or `[docs]`, then a window of rows, with `> ` before the selected one and two spaces before others. Folders come first, ending `/`. Sort each group ignoring case. Hide dot names.
- Up and Down move without wrapping. Enter opens a folder or chooses a file. Left goes to the parent, never above `ROOT`, selecting the folder you left. `.` shows or hides dot names, keeping the selection; if it vanishes, select the next visible item, or the last.
- Scroll as little as needed to keep the selection visible, leaving no blank rows while enough items exist. Opening a folder starts at the top; returning scrolls from the top.
- An empty folder shows `(empty)`. After resizing, keep the selected item visible.
- Draw on standard error. Print only the chosen path, relative to `ROOT` with `/`, on standard output.
- `--script FILE --height H` replays one key per line (`up`, `down`, `enter`, `left`, `.`, `resize N`, `q`) and prints a frame at the start and after each key. CRLF scripts work.
- Exit with 0 after choosing; 1 for `q`, Ctrl+C or the script ending; 2 for a bad root, key or height, or no terminal without `--script`. Always restore the terminal.

## Sample folder

```text
root/
  docs/
    archive/old.txt
    readme.txt
    Setup.txt
  empty/
  src/main.txt
  .env
  a.txt
  B.txt
  c.txt
  z.txt
```

## Build and check

Use `--script` with height 3. Each step starts a new run.

1. Press `down` three times. The frame is:

   ```text
   [.]
     empty/
     src/
   > a.txt
   ```

   Three more downs select `z.txt` below `B.txt` and `c.txt`; another changes nothing. Then `up` selects `c.txt` without scrolling.

2. Repeat those moves, then `resize 1`: only `c.txt` shows. `resize 5` shows `src/` to `z.txt`, with `c.txt` selected. `resize 20` shows all seven.
3. `enter`, `down`, `down`, `enter` prints `docs/Setup.txt` and exits with 0. In a new run, open `empty/` with `down`, `enter`; `enter` does nothing, and `left` selects `empty/` again. At height 2, open `src/` and return: rows are `empty/`, `> src/`.
4. `down` three times, then `.`: rows are `src/`, `.env`, `> a.txt`. Press `up`, then `.` again: `a.txt` is selected, under `src/`. `q` prints no path and exits with 1. Key `fly` exits with 2. Finally, test the real screen: run `pick root > out.txt` without `--script`. The list must still appear. Press Down three times, make the window shorter, and check that `a.txt` is still visible and selected. Press Enter: `out.txt` holds only `a.txt`. Run it again and press Ctrl+C: the cursor and normal typing must return.

## Hints

- Keep list, selection and scroll position apart from drawing.
- Let the real keyboard and the script feed the same actions.

## Extra challenge

Add a type-to-filter box that keeps the selected item when it still matches.
