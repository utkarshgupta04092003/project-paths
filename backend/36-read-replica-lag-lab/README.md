# 36. Read Replica Lag Lab

Build a test service with a main data store and a copy that updates late. It helps learners see why a saved change may seem to vanish, and how to handle that.

**Time:** about 10–14 hours

Before you start, you should know how to save records, apply a list of changes in order, and run work based on time.

## What to build

Keep two separate stores: the primary (receives writes) and the copy (also called a replica). Simulate the delay yourself.

- `PUT /records/{key}` takes a non-blank `value`, writes to the primary, and returns `200` with `key`, `value`, and `revision`. Revisions count all writes: 1, 2, 3, and so on. A blank value returns `400`.
- Each change is due on the copy 5 seconds after its write. Unless paused, the copy shows every due change, applied in revision order.
- `GET /records/{key}?source=primary` or `source=copy` returns `200` with `key`, `value`, and `revision`, or `404` if that store lacks the key. Copy replies also give `appliedRevision`, the latest revision the copy has applied. Any other source returns `400`.
- A copy read may add `minRevision=N`, a whole number above zero (otherwise `400`). If `appliedRevision` is below N, return `409` with `appliedRevision`, even if the key is missing.
- `POST /copy/pause` and `/copy/resume` return `200`. A paused copy applies nothing. On resume it applies all due changes at once; others wait until due.
- `GET /copy/status` returns `200` with `paused`, `primaryRevision`, `appliedRevision`, `pendingChanges`, and `lagSeconds`. Lag is the age of the oldest unapplied write, or 0.
- Keep both stores, pending changes, and the pause state after a restart.
- Let your tests set the current time.

## Sample writes

All times are on the same day.

| Time | Key | Value |
| :--- | ---: | ---: |
| 12:00:00 | plot | dry |
| 12:00:10 | plot | watered |
| 12:00:20 | shed | locked |
| 12:00:31 | plot | pruned |
| 12:00:40 | plot | harvested |
| 12:01:01 | shed | open |

## Build and check

1. See the delay. Write `dry`. At 12:00:05 the copy shows it. Write `watered` at 12:00:10. The primary shows `watered`, but the copy shows `dry`. At 12:00:14, lag is 4 and one change is pending. At 12:00:15 the copy shows `watered`, revision 2.
2. Ask for freshness. Write `locked`. A copy read of `shed` returns `404`. With `minRevision=3` it returns `409` and `appliedRevision` 2. At 12:00:25 the same request returns `200`, `locked`.
3. Pause. Pause at 12:00:30, then write `pruned` and `harvested`. At 12:01:00, primary revision is 5, applied is 3, pending is 2, and lag is 29. The copy shows `plot` as `watered`.
4. Catch up. Restart: the copy is still paused. Write `open` at 12:01:01. Resume at 12:01:02. Applied is 5, pending 1, lag 1. `plot` is `harvested`, but `shed` is still `locked`. At 12:01:06, applied is 6, lag is 0, and `shed` is `open`.

## Hints

- Store each change with its write time, not just the latest value.
- A missing record and an out-of-date copy are different answers.

## Extra challenge

Add a read mode that switches to the primary when the copy is too far behind, and says which store answered.
