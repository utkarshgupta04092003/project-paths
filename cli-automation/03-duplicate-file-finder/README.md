# 03. Duplicate File Finder

Build a tool that finds files with identical contents and can safely remove the extra copies. It helps people free space in messy download and photo folders.

**Time:** about 7–11 hours

Before you start, you should know how to walk nested folders, group items in a map (a key-to-value collection), and read a file in pieces.

## What to build

- `dupes FOLDER` groups files with the same bytes, whatever their names. Compare sizes first, then a hash (a short fingerprint of the contents) such as SHA-256 from a trusted library. Read in pieces, not all at once.
- Skip empty files, links, and names starting with a dot. Show paths relative to the folder, using `/`.
- Sort paths in a group by character code. Sort groups by wasted bytes (size × extra copies), largest first, then by first path.
- Print `Group N: C files, S bytes each`, then each path indented two spaces. End with `G groups, E extra files, W bytes wasted`. Keep these words even when a number is 1.
- `--delete` keeps the first path of each group. It only previews: `would delete: PATH` lines, then `E files would be deleted, W bytes`. Only `--delete --apply` removes them, printing `deleted: PATH` and `E files deleted, W bytes`. Before each removal, compare the bytes with the kept file again.
- Exit with 1 if a plain search finds duplicates, 0 if it finds none, 0 after a successful `--delete` preview or apply, and 2 for a missing folder or bad option.

## Sample folder

Create these with a script, with no line breaks.

| Path inside `dupes-sample/` | Contents |
| :--- | :--- |
| `a.txt`, `copy/a-copy.txt`, `copy/deep/again.txt` | `hello world` |
| `b.txt` | `HELLO WORLD` |
| `photo1.dat`, `more/photo2.dat` | letter `p`, 1,000 times |
| `z-other.dat` | letter `q`, 1,000 times |
| `empty1.txt`, `empty2.txt` | nothing |

## Build and check

1. Run `dupes dupes-sample`. Expect exit code 1 and:

   ```text
   Group 1: 2 files, 1000 bytes each
     more/photo2.dat
     photo1.dat
   Group 2: 3 files, 11 bytes each
     a.txt
     copy/a-copy.txt
     copy/deep/again.txt
   2 groups, 3 extra files, 1022 bytes wasted
   ```

2. Add `--delete`. The preview names `photo1.dat`, `copy/a-copy.txt`, `copy/deep/again.txt`, in that order, and `3 files would be deleted, 1022 bytes`. All files remain.
3. Add `--apply`. Those three disappear; six files remain. A plain run prints `0 groups, 0 extra files, 0 bytes wasted` and exits with 0.
4. Add `big1.dat` and `big3.dat`, each 5,000,000 letters `m`, and `big2.dat`, the same except its last byte is `n`. Expect one group holding only `big1.dat` and `big3.dat`, then `1 groups, 1 extra files, 5000000 bytes wasted`.

## Hints

- A file with a unique size never needs hashing.
- Keep finding and deleting as separate steps.

## Extra challenge

Add `--move-to FOLDER` so extra copies are moved aside, without overwriting, instead of deleted.
