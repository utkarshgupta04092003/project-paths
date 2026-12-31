# 02. Folder Size Reporter

Build a tool that shows what takes up space in a folder. It helps someone with a full disk decide where to look first.

**Time:** about 5–9 hours

Before you start, you should know how to write functions, sort by two values, read a file's size, and walk through folders inside folders (for example with recursion, a function that calls itself).

## What to build

- `sizes FOLDER` prints one line for each item directly inside: `SIZE NAME`, with `/` after folder names. A folder's size is the total of all files at any depth inside it.
- Sort by size, largest first. Break ties by name in character-code order. End with `Total: SIZE bytes in F files, D folders`, counting all depths but not the given folder itself.
- Skip names starting with a dot. Do not follow links (shortcuts that point elsewhere). An empty folder has size 0.
- `--top N` prints only the `N` largest files, as `SIZE PATH`, with paths relative to the folder and `/` on every system. Break ties by path. If there are fewer files, print them all.
- `--human` changes every size. Below 1,024 write `N B`. Otherwise use KB (1,024 bytes) with one decimal, rounding halves up; from 1,048,576 use MB the same way. The total then reads `Total: SIZE in ...`, without the word `bytes`.
- A missing folder, a path that is a file, or an `N` that is not a whole number above 0 prints an error and exits with code 2. Success exits with 0.

## Sample folder

Write a small script that creates each file as the letter `x` repeated the given number of times, with no line break.

| Path inside `sample/` | Bytes |
| :--- | ---: |
| `readme.txt` | 100 |
| `music/a.dat` | 3000 |
| `music/b.dat` | 1500 |
| `music/live/c.dat` | 500 |
| `photos/p1.dat` | 4096 |
| `photos/p2.dat` | 904 |
| `notes/n.txt` | 5000 |
| `.cache` | 9999 |

Also create the empty folder `empty/`.

## Build and check

1. Run `sizes sample`. Expect:

   ```text
   5000 music/
   5000 notes/
   5000 photos/
   100 readme.txt
   0 empty/
   Total: 15100 bytes in 7 files, 5 folders
   ```

2. Run `sizes sample --human`. The first three sizes are `4.9 KB`, then `100 B` and `0 B`. The last line is `Total: 14.7 KB in 7 files, 5 folders`.
3. Run `sizes sample --top 3`. Expect `5000 notes/n.txt`, `4096 photos/p1.dat`, `3000 music/a.dat`. With `--top 20`, seven lines appear, ending `100 readme.txt`.
4. Add `zz.dat` with 5,000 bytes. The plain report lists it fourth, after `photos/`, and totals 20100 bytes in 8 files. `--top 2` shows `notes/n.txt`, then `zz.dat`. `--top 0` and `sizes sample/readme.txt` exit with code 2.

## Hints

- Let one function return the size and counts for a folder.
- Keep sizes as whole bytes until you print them.

## Extra challenge

Add `--by-type` to total the bytes and files for each extension.
