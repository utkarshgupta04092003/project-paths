# 21. Restore Point Shipping Drill

Protect a shop's stock records by taking snapshots (full copies at one moment) and sending later changes to an archive. Then destroy the main copy and measure how much recent work you lost.

**Time:** about 12–17 hours

Before you start, you should know how to save records in files or a database, and use checksums (fingerprints that reveal changes).

## What to build

- A simulator replays a day by minute number, without real waiting. Each event has a number, minute, item and stock change. The primary (main copy) stores events and current stock.
- Take snapshots at minutes 9 and 22. Each records stock, its last event number and a checksum.
- At minutes 10, 15, 20, 25, 30 and 35, ship all unarchived events as one segment (a numbered file) with a checksum. A failed shipment leaves no usable segment; the next one resends.
- `--loss T` stops the day as minute `T` begins: no event, snapshot or shipment at `T` or later happens. The primary is deleted.
- `restore` accepts only an empty folder. It takes the newest valid snapshot, then applies events in number order. It skips ones already included and stops at the first missing or damaged one.
- Report the last recovered event, the lost events and the **loss window**: `T` minus the minute of the oldest lost event, or 0 if none. The target is met at 4 or less.

## Sample events

Written as number, minute, item, change:

```text
1,1,rice,50      11,19,flour,-12
2,3,oil,20       12,21,rice,-20
3,4,rice,-5      13,23,salt,10
4,6,salt,30      14,24,oil,6
5,8,oil,-2       15,26,flour,-8
6,11,rice,-10    16,28,rice,-15
7,12,flour,40    17,31,salt,-12
8,14,salt,-5     18,33,oil,-4
9,16,rice,25     19,34,flour,5
10,17,oil,-8     20,36,rice,-1
```

## Build and check

Stock is listed as rice, oil, salt, flour.

1. Run the whole day without `--loss`. Stock is 24, 12, 23, 25. Snapshots end at events 5 and 12. Segments cover 1–5, 6–8, 9–11, 12–14, 15–16 and 17–19.
2. Rerun from empty with `T` = 37 and restore: through event 19, stock 25, 12, 23, 25; event 20 lost, window 1, met. Restoring into that filled folder is refused.
3. Rerun with `T` = 30: through 14, stock 40, 16, 35, 28, window 4, met. `T` = 31: through 16, window 0. `T` = 35: through 16, 3 lost, window 4. `T` = 37 with the minute 35 shipment failing: through 16, 4 lost, window 6, missed.
4. Use copies of step 2's archive and snapshots, with `T` = 37. Change a byte in segment 15–16: through 14, 6 lost, window 11, missed. In a fresh copy, damage only snapshot 12: restore from snapshot 5 reaches 19. Also delete segment 9–11: through 8, stock 35, 18, 25, 40, 12 lost, window 21, missed.

## Hints

- A snapshot may already include part of a segment.
- A segment's name is a claim. Check what is inside it.

## Extra challenge

Search shipping intervals for the one with the fewest shipments that meets the target for every loss minute.
