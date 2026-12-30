# 58. Large Event Store Migration

Move a shop's saved order events to a newer format in stages. It helps developers change old data without changing what customers' orders say.

**Time:** about 16–24 hours

Before you start, you should know how to build current state by replaying events (saved facts), process data in batches, and recover a stopped job.

## What to build

- `POST /events` takes `eventId`, `orderId`, `version` (1 or 2), `type` (`created`, `paid`, `cancelled`), `amount` for `created`, and optional `note` in version 2. Return `201`. An identical repeat returns `200`; a changed one `409`. Bad fields return `400`. An order starts with `created`, then allows one of `paid` or `cancelled`, else `409`.
- Store events in the old store. Migration writes version 2 copies into a separate new store; version 1 gets a `null` note.
- `GET /views/{old|new}` returns `200` with `events`, order counts for `created`, `paid`, `cancelled`, and `paidTotal`. `GET /orders/{orderId}` returns `200` with `status`, `amount`, `note`, and `source` (`old` until switched, then `new`).
- `POST /migration/batches` takes `size` and copies the next events in saved order. Return `200` with `processed`, `position` (total finished), and `remaining`. Optional `crashAfter` exits the process after that many copies, before saving the batch position.
- `GET /migration/check` returns `200` with `match` and `differences`, the order IDs whose status, amount, or note differ.
- `POST /migration/switch` returns `200` when nothing remains and views match, else `409`. Then new events go to both stores.

## Sample events

Generate orders `o-0001` to `o-1000`, in number order. Each has a `created` event with amount equal to its number. Use version 1, except every 100th order uses version 2 with note `gift`. Its event ID is the order ID plus `-c`. Right after it, add the version 1 follow-up, if any.

| Order number | Follow-up | Event ID ending |
| :--- | ---: | ---: |
| Divisible by 10 | cancelled | -x |
| Odd | paid | -p |
| Other even | none | none |

## Build and check

1. Read both versions. Load 1,600 events. The old view shows 400 created, 500 paid, 100 cancelled, and `paidTotal` 250000. `o-0100` is cancelled with note `gift`; `o-0001` has a `null` note.
2. Start moving. Copy 400: `remaining` is 1200. Switching returns `409`, and reads still say `old`.
3. Crash and resume. Request 400 with `crashAfter` 150. Restart and request 400: `position` is 800, and the new view has exactly 800 events. Copy 800, leaving 0. Another batch processes 0. Both views match step 1.
4. Verify and switch. In the new store, change `o-0007`'s amount to 700. The check names only `o-0007`; switching returns `409`. Restore 7 and switch. Add `o-0002-p`. Both views show 1,601 events, 399 created, 501 paid, and total 250002. A second payment with a new ID returns `409`.

## Hints

- Some of a batch may already exist after a crash.
- Matching totals can hide two opposite mistakes.

## Extra challenge

Accept new events while batches run, and report how far the new store lags behind.
