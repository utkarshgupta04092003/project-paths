# 08. Folder Backup Tool

Build a tool that saves snapshots (the state of a folder at one moment) and restores them. It helps people recover files they changed or deleted.

**Time:** about 18–26 hours

Before you start, you should know how to hash file contents (make a fingerprint), design a storage layout, and write files safely through a temporary file.

## What to build

- `backup run SOURCE STORE --at TIME` saves a snapshot with ID 1, 2, and so on. Keep each distinct content once, as its raw bytes in `STORE/objects/SHA256`. A manifest (list of paths and hashes) goes in `STORE/snapshots/`, written last. Print `snapshot ID: F files, N new contents`. Skip dot names and links.
- `backup list STORE` prints `ID TIME F files B bytes` for complete snapshots.
- `backup restore STORE ID TARGET [--apply]` previews `would create: PATH` lines and `N files to restore`, or restores and prints `N files restored`. Count only missing files. If an existing file differs, print `Conflict: PATH`, write nothing, and exit with 1. Leave extra files alone.
- `backup verify STORE` prints `ok: N objects`, or `damaged object HASH`, then `snapshot ID: PATH` for each use. Restore refuses, with exit code 1, a snapshot needing a damaged object.
- `backup prune STORE --keep K [--apply]`, where `K` is at least 1, previews or removes older snapshots and unused objects. Print `would remove S snapshots, O objects` or `removed S snapshots, O objects`.
- `--fail-after N` on `run` stops after storing `N` new contents, with exit code 3.
- Success exits with 0, damage or conflicts with 1, bad input (including a store inside the source) with 2.

## Sample folder

No line breaks. Use times one hour apart, starting `2030-05-01T09:00:00Z`.

| Path inside `work/` | Contents |
| :--- | ---: |
| `a.txt` | `alpha` |
| `b.txt` | `bravo` |
| `docs/c.txt` | `charlie` |
| `docs/copy-of-a.txt` | `alpha` |
| `empty.txt` | (nothing) |

## Build and check

1. Run a backup: `snapshot 1: 5 files, 4 new contents`. `list` shows 5 files, 22 bytes. Restore 1 into `out` with `--apply`: 5 restored. Repeat: 0 restored.
2. Change `b.txt` to `bravo two`, delete `docs/c.txt`, add `d.txt` containing `delta`. Snapshot 2 has 5 files, 2 new; it lists as 24 bytes. Run again: snapshot 3, 0 new. Restoring 2 into `out` reports `Conflict: b.txt` and does not create `d.txt`.
3. In the object holding `charlie`, change one letter. `verify` reports it under `snapshot 1: docs/c.txt` and exits with 1. Restoring 1 into a new folder writes nothing; restoring 2 works. Put the letter back: `ok: 6 objects`.
4. `prune --keep 2` previews 1 snapshot, 2 objects. Apply it; `verify` shows `ok: 4 objects`. Add `f.txt` (`foxtrot`) and `g.txt` (`golf`). Run with `--fail-after 1`: `list` shows only 2 and 3. Run normally: `snapshot 4: 7 files, 1 new contents`.

## Hints

- A snapshot exists only once its manifest is complete.
- Before pruning, collect every hash the kept manifests use.

## Extra challenge

Add `backup diff STORE ID1 ID2` to list added, changed and removed paths.
