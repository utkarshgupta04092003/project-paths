# 26. Old Release Cleaner

Build a tool that frees disk space in a release store without deleting anything still needed. It helps a team clean up without losing the ability to roll back.

**Time:** about 11–15 hours

Before you start, you should know how to read and delete files, work with JSON and calculate days between dates.

## What to build

- The store has release records and layers (files a release is made of, often shared). Publishing writes new layers first and the record last.
- Keep a release if any of these holds: it is an environment's current release; it is the rollback release (the latest one in that environment's history that differs from the current); it is pinned (marked never delete); it was published 14 days ago or less; or it is one of the 2 newest.
- Delete other release records first, then layers no record uses. Keep an unused layer uploaded today or yesterday, as a publish may be running.
- `plan --today DATE` only prints, with KB freed. `apply` does it. A switch `stop-after-records` crashes between the two deletions.
- If any record points to a missing layer, stop and delete nothing.

## Sample store

Each release uses three layers. Release `rNN` has its own layer `aNN` of NN KB. A shared layer was uploaded with the first release using it.

| Release, published 2027 | Shared layers |
| :--- | ---: |
| r01, Jan 5 | base1, lib1 |
| r02, Jan 12 | base1, lib1 |
| r03, Jan 20 | base1, lib2 |
| r04, Feb 2 | base1, lib2 |
| r05, Feb 10 | base2, lib2 |
| r06, Feb 18 | base2, lib3 |
| r07, Feb 25 | base2, lib3 |
| r08, Mar 5 | base2, lib3 |
| r09, Mar 17 | base3, lib3 |
| r10, Mar 17 | base3, lib4 |
| r11, Mar 20 | base3, lib4 |
| r12, Mar 28 | base3, lib4 |

Sizes in KB: `base1` 80, `base2` 85, `base3` 90, `lib1` 30, `lib2` 35, `lib3` 40, `lib4` 45. Two layers belong to no record: `x1` (7 KB, uploaded Mar 30) and `x2` (9 KB, Mar 29). The whole store is 499 KB.

Histories, oldest first: prod `r02, r04, r07, r04`; staging `r06, r08, r08`; dev `r11, r12`. `r01` is pinned.

## Build and check

1. `plan --today 2027-03-31` lists releases r02, r03, r05 and layers a02, a03, a05, x2: 19 KB. No file changes.
2. Run `apply` with `stop-after-records`: three records are gone, all layers remain. Run `apply` again: the four layers go, leaving 480 KB. A third run deletes nothing.
3. Unpin r01 and apply on the same day. It deletes r01, `a01` and `lib1` (31 KB). `base1` stays. The store is 449 KB.
4. Apply with today `2027-05-01`: r09 and r10 go, with `a09`, `a10` and `x1` (26 KB). The store is 423 KB. Then remove `base3` by hand and run `apply` with today `2027-06-01`: it refuses and changes nothing.

## Hints

- First find everything to keep. Deleting is what is left over.
- Why are records deleted before layers, not after?
- A history can contain the same release twice.

## Extra challenge

Let publishing run during a cleanup. Use a lock so that a layer the new release reuses cannot be deleted first.
