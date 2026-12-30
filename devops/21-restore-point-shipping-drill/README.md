# 21. Restore Point Shipping Drill

Measure how much recent work survives a simulated primary loss using a snapshot plus a transaction stream.

**Time:** about 15–21 hours

Before you start, you should know database backups.

## What to build

- Take a snapshot after a known event.
- Archive a verified contiguous prefix after it.
- Refuse to skip missing event IDs.
- Report the last recoverable minute and lost events.

## Sample fixture

Events 1–5 arrive at minutes 10,12,16,19,21. Snapshot includes 1 and 2. Archive initially contains 3 and 4. Simulate loss at minute 22; target maximum loss is four minutes.

## Build and check

1. Restore the snapshot and confirm events 1 and 2.
2. Replay archived events and confirm 1–4. The last recoverable minute is 19 and the gap is three minutes.
3. Remove archived event 3 and retry: stop at 2, report 10 minutes and flag the target as missed.
4. Restore 3 and replay successfully, then verify event 5 is the only missing event.

## Hints

- Keep a manifest of archive ranges with the snapshot.

## Extra challenge

Choose snapshot and shipping intervals under a fixture storage budget.
