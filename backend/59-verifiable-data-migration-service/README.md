# 59. Verifiable Data Migration Service

Move a changing set of orders to a new store, prove that both copies agree, and shift reads in stages. It helps a team replace a database without stopping its shop.

**Time:** about 18–26 hours

Before you start, you should know how to page through a large table, keep a change log (an ordered list of writes), and compare rows between two stores.

## What to build

- `POST /orders` (`201`), `PUT /orders/{id}` (`200`), and `DELETE /orders/{id}` (`204`) write to the source and log each change. Orders have `id`, `amount`, and `status`. `GET /orders/{id}` returns `200` with `servedBy`, or `404`.
- `POST /migration/start` returns `201` and saves the current log position. `POST /migration/copy` takes `batchSize`, copies current rows after the last copied ID, and returns `200` with `remaining`.
- `POST /migration/catch-up` applies unapplied log changes to the destination and returns `200` with `applied` and `lag` (changes left).
- `GET /migration/verify` returns `200` with `match`, both counts, both amount totals, and `badRanges`. Range 1 is order numbers 1–1000, range 2 is 1001–2000, and so on. Compare every field.
- `PUT /migration/reads` takes `percent`: 0, 10, 50, or 100. Orders whose number modulo 100 is below `percent` are read from the destination. Return `400` for other values. Above 0 requires copying done and a fresh match, else `409`; 0 is always allowed.
- While `percent` is above 0, apply writes to both stores before replying.
- `POST /migration/repair` takes `range`, makes that destination range equal the source, and returns `200`.
- Keep the log, progress, and percentage after a restart.

## Sample data

Load `ord-00001` to `ord-20000` straight into the source. Each is `open`, with amount `(number mod 100) + 1`. The total is 1,010,000.

After five copy batches of 1,000, make these writes.

| Request | Order | New amount |
| :--- | ---: | ---: |
| PUT | ord-00001 | 500 |
| PUT | ord-15000 | 500 |
| DELETE | ord-00002 | none |
| POST (status open) | ord-20001 | 500 |

## Build and check

1. Copy while writing. Start, copy five batches, make the writes, then copy until `remaining` is 0. Verify: source 20,000 rows, total 1,011,494; destination 20,001 and 1,010,999. `badRanges` is `[1]`. Asking for 10 percent returns `409`.
2. Catch up. `applied` is 4 and `lag` is 0. Both sides show 20,000 and 1,011,494.
3. Shift reads. Set 10. `ord-00005` comes from the destination, `ord-00050` from the source. Set `ord-00005` to 900; it reads 900. Change `ord-07007` directly in the destination to 9999. `badRanges` is `[8]`, and 50 percent returns `409`. Set 0. Restart: `ord-00005` is served by the source.
4. Repair and finish. Repair range 8. Verify matches, with total 1,012,388. Set 100. `ord-00050` comes from the destination, and `ord-00002` returns `404`.

## Hints

- Save the log position before the first batch.
- Applying the same change twice should be harmless.

## Extra challenge

Make the destination the only write target, with a way to copy later writes back before rollback.
