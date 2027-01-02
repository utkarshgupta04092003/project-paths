# 28. Ignored File Explainer

Build a tool that says which files a set of ignore rules skips, and which rule decided. It helps people find out why a file is missing from a backup or a commit.

**Time:** about 9–13 hours

Before you start, you should know recursion (a function calling itself for subfolders) and wildcards (symbols such as `*` that stand for other characters).

## What to build

- `why list FOLDER` and `why explain FOLDER PATH`. Print `ignored PATH (FILE:LINE PATTERN)`, `included PATH (FILE:LINE PATTERN)` or `included PATH (no rule)`. List files only (`.myignore` files too), sorted, using `/`.
- Any folder may hold a `.myignore`, whose rules apply inside it. Skip blank lines and `#` comments, and trim trailing spaces.
- `*` matches any characters except `/`; `?` matches exactly one. `**/` means zero or more folders. Matching is case-sensitive on every system.
- A trailing `/` matches folders only. A pattern with any other `/` starts at its `.myignore` folder (a leading `/` only marks this). Without one, it matches a name at any depth below.
- Check root rules first, then deeper files, each top to bottom. The last match wins. `!` means include.
- An ignored folder is closed: everything inside is ignored by the folder's rule, and later rules cannot bring it back.
- Exit with 0, or 2 for a missing folder or path.

Write your own matcher; do not call Git.

## Sample tree

`demo/.myignore`:

```text
# build output
*.log
!keep.log
build/*
!build/keep.txt
/todo.txt
temp/
!temp/saved.txt
docs/**/draft?.md
**/cache
src/*.tmp
```

`demo/src/.myignore`:

```text
!debug.log
gen/
/local.cfg
```

Add these empty files:

```text
app.log  keep.log  old.LOG  todo.txt  cache
build/app.bin  build/keep.txt  build/sub/deep.txt
temp/saved.txt  notes/temp  notes/todo.txt
docs/draft1.md  docs/draft10.md  docs/a/b/draft2.md
lib/cache/data.bin
src/debug.log  src/other.log  src/x.tmp  src/local.cfg
src/lib/y.tmp  src/lib/local.cfg
src/gen/out.c  src/lib/gen/z.c
```

## Build and check

1. Root rules for files: `app.log` is ignored by line 2, `keep.log` included by line 3, `build/keep.txt` included by line 5, `todo.txt` ignored by line 6. `old.LOG` and `notes/todo.txt` match no rule.
2. Folders and `**`: `temp/saved.txt` is ignored by line 7, `build/sub/deep.txt` by line 4, `lib/cache/data.bin` and `cache` by line 10. `notes/temp` is included. Both `draft1.md` and `draft2.md` are ignored; `draft10.md` is not.
3. Nested rules: `src/debug.log` is included by `src/.myignore:1`. `src/gen/out.c` and `src/lib/gen/z.c` are ignored by its line 2, `src/local.cfg` by line 3. `src/lib/local.cfg` and `src/lib/y.tmp` are included.
4. `list` shows 25 files: 14 ignored, 11 included. Change `build/*` to `build/`: `build/keep.txt` is now ignored by line 4, giving 15 and 10.

## Hints

- Match one path part at a time.
- Decide each folder before looking inside it.

## Extra challenge

Warn about rules that never decide any file or folder.
