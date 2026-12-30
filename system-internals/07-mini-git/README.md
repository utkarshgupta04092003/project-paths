# 07. Mini Git

Build a small version control tool that saves snapshots of a folder and switches between them. It helps you understand what Git stores.

**Time:** about 20–28 hours

Before you start, you should know how to walk folders, work with bytes, and call a SHA-1 hash function (it turns bytes into a 40-character ID). SHA-1 is fine for learning, not for security.

## What to build

- `init` creates `.mgit`. An object is `TYPE LENGTH`, a zero byte, then content. Its ID is the SHA-1 of all of this. Store it uncompressed at `.mgit/objects/<first 2>/<other 38>`, once only.
- A `blob` holds file bytes. A `tree` holds lines `BLOB_ID PATH`, sorted by path bytes, using `/`. A `commit` holds `tree ID`, `parent ID` (absent at first), and `message TEXT`. Every line ends with a line feed. No dates.
- `commit MESSAGE` snapshots every file outside `.mgit`, or prints `nothing to commit`.
- `status` prints `new`, `changed`, or `deleted` with each path, sorted by path, or `clean`. `log` prints `ID message`, newest first.
- `branch NAME` points a name at the current commit. `checkout NAME_OR_ID` restores files. The first branch is `main`. An ID checkout leaves you on no branch.
- Checkout refuses `uncommitted changes` or `unknown name` without touching files. `branch` refuses an existing name.
- `verify` rehashes every object and prints `ok`, or `corrupt ID`.

## Sample folder

`a.txt` holds `apple`, `c.txt` holds `apple`, and `docs/b.txt` holds `banana`. Each file ends with one line feed, not CRLF.

## Build and check

1. Run `init`, then `status`: `new a.txt`, `new c.txt`, `new docs/b.txt`. Commit `first`: exactly 4 objects exist, because equal files share a blob. The `a.txt` blob ID must match `git hash-object --no-filters a.txt`. Any SHA-1 tool run on an object file must give that file's ID.
2. Change `a.txt` to `apricot`, delete `c.txt`, add `d.txt` with `date`. `status` shows `changed a.txt`, `deleted c.txt`, `new d.txt`. Commit `second`: 8 objects.
3. Run `branch side` and `checkout side`. Change `docs/b.txt` to `blueberry` and commit `on side`: 11 objects; `log` shows `on side`, `second`, `first`. Checkout `main`: `b.txt` says `banana` and `log` shows two commits.
4. Checkout the first commit's ID: `a.txt` says `apple`, `c.txt` returns, `d.txt` disappears. Return to `main`. Edit `a.txt`; `checkout side` must refuse. Undo the edit. In another folder, repeat step 1: the commit ID is identical. Change one byte in a blob object; `verify` names it.

## Hints

- A branch is a small file holding one commit ID.
- Compare three path lists to plan a checkout safely.

## Extra challenge

Add `merge NAME` for changes to different files. Report a conflict when both changed the same file.
