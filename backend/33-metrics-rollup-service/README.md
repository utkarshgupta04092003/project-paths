# 33. Metrics Rollup Service

Build an API that combines measurements into one-minute totals, even when some arrive late. It helps a greenhouse keeper chart sensor readings that are sometimes delayed.

**Time:** about 8–12 hours

Before you start, you should know how to work with timestamps, group records by time, and handle the same request arriving twice.

## What to build

- `POST /measurements` takes `id`, `time` (when it was measured), and `value`, a whole number from 0 to 1000. Return `201` when it is counted. Return `400` for an empty ID, a bad time or value, or a time later than the server's current time.
- A minute window includes its start and excludes the next minute's start. A window stays open until the time reaches 2 minutes after its end. Then it is final.
- After the `400` checks, look up the ID. A saved ID with the same time and value returns `200` and changes nothing, even if the window is final. A saved ID with different data returns `409`.
- A new ID for a final window returns `422` (understood but not accepted) and is not saved.
- `GET /rollups?from=…&to=…` returns `200` with `windows`, sorted by start. Each has `start`, `count`, `sum`, `min`, `max`, and `final`. Include windows that start at or after `from` and before `to`, and have data. Return `400` if either limit is missing or invalid, or `from` is not before `to`.
- Keep accepted measurements after a restart. Count correctly when many arrive together.
- Let your tests set the current time and hold it still.

## Sample measurements

All times are on 2030-03-04, in UTC.

| ID | Time | Value |
| :--- | ---: | ---: |
| m1 | 10:01:05 | 3 |
| m2 | 10:01:40 | 7 |
| m3 | 10:02:10 | 5 |
| m4 | 10:01:50 | 2 |
| m5 | 10:01:59 | 9 |
| m6 | 10:02:00 | 4 |

## Build and check

1. Roll up. At 10:02:30, send m1, m2, and m3. Query from 10:01 to 10:03. Window 10:01 has count 2, sum 10, min 3, max 7. Window 10:02 has count 1 and sum 5. Neither is final.
2. Correct a window. At 10:03:59, send m4. Window 10:01 now has count 3, sum 12, min 2. Window 10:02 is unchanged. Send m4 again and get `200`; the sum stays 12. Send m4 with value 8 and get `409`.
3. Close a window. At 10:04:00, send m5 and get `422`. Window 10:01 is final with sum 12. m4 again still returns `200`. Send m6 and get `201`: window 10:02 has count 2, sum 9, min 4. A time of 10:10:00 with a new ID returns `400`.
4. Arrive together. Still at 10:04:00, send 100 new IDs at once, each at 10:03:00 with value 1. All return `201`. Then send ID `d1` (10:03:30, value 5) 20 times at once: one `201` and nineteen `200`. Restart. From 10:01 to 10:04, the counts are 3, 2, and 101, and the sums are 12, 9, and 105.

## Hints

- The time a reading was taken and the time it arrived answer different questions.
- Keeping accepted measurements lets you rebuild any total and check it.

## Extra challenge

Add one-hour windows that always agree with their minute windows.
