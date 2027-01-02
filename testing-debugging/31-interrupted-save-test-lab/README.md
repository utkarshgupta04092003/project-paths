# 31. Interrupted Save Test Lab

Build a test lab that stops a file save after every step and checks what can be read afterwards. It helps anyone whose app must never lose a user's notes.

**Time:** about 9–13 hours

Before you start, you should know files, renaming, error handling and unit tests.

## What to build

- A fake disk in memory. Each file has `seen` content (what the program reads) and `safe` content (what survives a power cut).
- `write` adds to `seen`. `sync` copies `seen` to `safe`. `create` makes an empty file, replacing any old one. `empty` clears both contents.
- `create`, `empty`, `rename` and `delete` last at once. Rename replaces the target. This is a simplified disk, not a promise about real ones.
- An app crash keeps `seen`. A power cut replaces every file's `seen` with `safe`.
- The lab runs each saver, stops after k steps (including k=0), applies both kinds of stop, loads the notes and reports `old`, `new`, `damaged` or `missing`. Anything other than the complete old or new text is damaged.
- Start each run with `notes` holding `OLD`, both seen and safe.

## Sample savers

The new text `NEW1NEW2` is written in two chunks. `tmp` is a temporary file and `bak` a backup.

| Saver | Steps in order |
| :--- | :--- |
| A | empty notes; write NEW1; write NEW2; sync notes |
| B | create tmp; write NEW1; write NEW2; rename tmp to notes |
| C | create tmp; write NEW1; write NEW2; sync tmp; rename tmp to notes |
| D | rename notes to bak; create notes; write NEW1; write NEW2; sync notes; delete bak |

Writes go to `tmp` in B and C, and to `notes` otherwise. Loading: A, B and C delete any `tmp` and read `notes`. D first checks for `bak`: if present, it deletes `notes` (if any) and renames `bak` to `notes`. Then it reads.

## Build and check

1. Saver A. App crash, k=0 to 4: `old`, `damaged`, `damaged`, `new`, `new`. Power cut: `old`, `damaged`, `damaged`, `damaged`, `new`.
2. Saver B gives `old` for k=0 to 3 and `new` at 4 after an app crash. After a power cut at k=4 it is `damaged` (empty).
3. C gives `old` for k=0 to 4 and `new` at 5; D gives `old` for k=0 to 5 and `new` at 6, for both stops. Loading twice gives the same answer. In all 46 runs, exactly 6 are damaged.
4. Make the second write fail with `disk full`; each saver stops and reports the error. Then load: A is `damaged`, B, C and D are `old`. Also stop D's recovery between its delete and rename, and load again: `old`.

## Hints

- Describe each saver as data, so one runner can stop any of them.
- Rebuild the disk before every run.

## Extra challenge

Add a save counter and checksum (a number that detects changed content), then keep two alternating copies.

## Check your findings

| Claim | Truth |
| :--- | ---: |
| B is safe because app crash tests pass | false |
| A is safe because it ends with `sync` | false |
| D is safe without its recovery step | false |
| C needs `tmp` synced before the rename | true |
