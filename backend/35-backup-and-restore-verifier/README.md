# 35. Backup and Restore Verifier

Build a service that backs up a small order database and proves the backup can be restored. It helps a shop owner trust a backup before the day it is needed.

**Time:** about 8–12 hours

Before you start, you should know how to read and write a database, copy its data to a file and load it back, and calculate a checksum (a short fingerprint of a file's bytes).

## What to build

- `POST /orders` takes `orderId` and a whole-number `amount` above zero, and returns `201`. Return `400` for bad input and `409` for a used ID. `GET /orders` returns `200` with all orders.
- `POST /backups` writes a backup file and returns `201` with `backupId` and `manifest`: `rowCount`, sorted `ids`, and `total` amount. Save the manifest and the file's checksum outside the backup file. The manifest and file must describe the same moment.
- `POST /backups/{id}/verify` returns `200` with a report. It restores into a new, separate test database, never the original.
- The report has `result` (`passed` or `failed`), `error`, `restored` (the restored copy's `rowCount`, `ids`, and `total`), and `checks` for `checksum`, `rowCount`, `ids`, and `total`. Each check is `matched`, `mismatched`, or `not_run`. Compare with the manifest, not with today's data.
- `error` is `null` unless one of these applies. If the file is missing, set `error` to `missing_file` and every check to `not_run`. If the checksum differs, set `corrupt_backup` and do not restore. In both cases, `restored` is `null`.
- `GET /backups/{id}` returns `200` with the manifest and latest report (`null` before any check), also after a restart. Unknown backup IDs return `404`.
- For testing, verify accepts `dropOrderId`, which removes that row from the restored copy before comparing.

## Sample orders

| Order ID | Amount |
| :--- | ---: |
| o1 | 50 |
| o2 | 75 |
| o3 | 100 |
| o4 | 125 |
| o5 | 150 |

## Build and check

1. Back up. Add the five orders and create a backup. The manifest has 5 rows, IDs o1 to o5, and total 500. Posting o1 again returns `409`.
2. Restore. Add o6 with amount 40, then verify. The result is `passed`, all four checks match, and `restored` shows 5 rows and 500. The original still has 6 orders totalling 540.
3. Catch a difference. Verify with `dropOrderId` o3. The result is `failed`: checksum matches, the other three do not. `restored` shows 4 rows and 400. An unknown backup ID returns `404`.
4. Damage the file. Keep a copy, then cut the backup file to half its bytes. Verify: `failed`, `corrupt_backup`, checksum `mismatched`, others `not_run`. Restart and read the same report. Delete the file and verify to get `missing_file`. Put the copy back and verify: `passed`. The original still totals 540.

## Hints

- A backup job that finishes without errors has not yet shown that the data can come back.
- Make sure your restore code cannot be pointed at the original database by mistake.

## Extra challenge

Keep every report and show when each backup last passed.
