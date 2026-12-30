# 18. Audit Log Query Service

Build an API that stores a history of who changed what, and lets people page through it. It helps an office administrator review changes without missing or repeating any.

**Time:** about 8–12 hours

Before you start, you should know how to use query parameters, sort and filter stored records, and split a long list into pages.

## What to build

- `POST /changes` takes `id`, `at` (a UTC time), `userId`, `action` and `target`. Return `201`. Repeating an identical record returns `200`; reusing an ID with different fields returns `409`. Missing, blank or invalid values return `400`. Records cannot be edited or deleted.
- `GET /changes` returns `200` with `items` and `nextCursor`. Sort newest `at` first. For equal times, sort by `id` in reverse text order.
- Optional filters are `userId`, `from` (included) and `to` (not included). `limit` is 1–100, default 20.
- A **cursor** is a marker for the last item you received. Send it as `after`, with the same filters, to get only items that sort after it. Newer records added meanwhile do not appear.
- `nextCursor` is `null` when no more matching items exist, including when the last page is full.
- Return `400` for an invalid time, `from` not earlier than `to`, a bad limit or an unreadable cursor.
- Keep records after a restart.

## Sample changes

All are on `2027-06-01`, in UTC.

| ID | Time | User | Action | Target |
| :--- | ---: | ---: | ---: | ---: |
| c01 | 09:00 | mina | create | doc-1 |
| c02 | 09:05 | ravi | update | doc-1 |
| c03 | 09:05 | mina | update | doc-2 |
| c04 | 09:05 | mina | delete | doc-2 |
| c05 | 09:10 | ravi | create | doc-3 |
| c06 | 09:15 | mina | update | doc-3 |
| c07 | 09:15 | ravi | update | doc-3 |
| c08 | 09:20 | mina | create | doc-4 |

## Build and check

1. Store and filter. Add all eight. `userId=mina` gives c08, c06, c04, c03, c01 and a `null` cursor. Sending c01 again returns `200`; changing its target returns `409`.
2. Page while data changes. With `limit=3`, get c08, c07, c06. Add `c09` at 09:25 (mina, create, doc-5). Follow the cursor to get c05, c04, c03, then c02, c01 with a `null` cursor. A fresh query with `limit=3` starts c09, c08, c07.
3. Filter by time. Use `from` 09:05, `to` 09:15 and `limit=2` (send full date-times). Get c05, c04, then c03, c02 with a `null` cursor. Then try `from=yesterday`, swapped times, `limit=0` and `after=abc`. Each returns `400`.
4. Restart and grow. With a script, add `g0001` to `g1000`, all by user `bulk` at `2027-06-02T10:00:00Z`. Page through `userId=bulk` with `limit=100`. There are 10 pages, from g1000 down to g0001, with no repeats. The tenth cursor is `null`.

## Hints

- Skipping a number of rows breaks when new records arrive. Remember a position instead.
- A time alone cannot mark a position when times tie.

## Extra challenge

Export every record in a chosen time range as a downloadable CSV file.
