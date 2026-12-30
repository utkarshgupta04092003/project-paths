# 41. Batch Data Reconciliation Service

Build an API that compares two order files and lists what does not match. It helps a finance clerk check a shop's records against a payment record.

**Time:** about 10–14 hours

Before you start, you should know how to read CSV (comma-separated text), group records by a key, return results in pages, and stop two requests from saving the same thing twice.

## What to build

- `POST /reconciliations` takes JSON with `fileA` and `fileB`, each a CSV string. Accept bodies up to 5 MB. Return `201` with `id` and the counts `matched`, `mismatch`, `onlyA`, `onlyB`, and `duplicate`.
- Each file starts with `order_id,amount,status`. An ID is a whole number above zero. An amount is digits with up to two decimal places. A status is `paid` or `refunded`. Any bad header or row returns `400` with `file` and `line` (the header is line 1) and saves nothing.
- Each ID gets exactly one result. It is `duplicate` if it appears twice in either file. Otherwise it is `only_a`, `only_b`, `mismatch`, or `matched`. Compare amounts as exact values, so `40` equals `40.00`. Row order does not matter.
- `GET /reconciliations/{id}/differences?limit=2&after=0` returns `200` with `items` (all results except `matched`) and `nextAfter`. Sort by numeric order ID, above `after`. `limit` is 1–100. `nextAfter` is the last ID returned, or `null` when nothing is left.
- Each item has `orderId` and `type`. A mismatch lists the differing `fields`. A duplicate lists `linesA` and `linesB`.
- Posting the same two strings again returns `200` with the first response, even if both posts arrive together. Keep reports after a restart. Unknown IDs return `404`.

## Sample files

`fileA`:

```csv
order_id,amount,status
1,10.00,paid
2,25.50,paid
3,8.00,paid
5,12.00,paid
5,12.00,paid
6,40,paid
10,5.00,refunded
```

`fileB`:

```csv
order_id,amount,status
2,27.50,paid
1,10.00,paid
4,15.00,paid
5,12.00,paid
6,40.00,paid
10,5.00,paid
```

## Build and check

1. Classify the sample. Get `201` with `matched` 2, `mismatch` 2, `onlyA` 1, `onlyB` 1, and `duplicate` 1. Change `25.50` to `abc` and get `400` with `file` `fileA` and line 3.
2. Page the differences with `limit=2`. Page one holds 2 (mismatch, `amount`) and 3 (only A), with `nextAfter` 3. Page two, after 3, holds 4 (only B) and 5 (duplicate, `linesA` 5 and 6, `linesB` 5). Page three, after 5, holds 10 (mismatch, `status`), with `nextAfter` `null`.
3. Repeat safely. Send the sample again and get `200` with the same `id`. Restart, then read the same pages. Swap the two files: get a new `id`, `onlyA` 1 (order 4), and `onlyB` 1 (order 3).
4. Go larger. Generate File A with IDs 1–100,000, all `10.00,paid`. Copy it as File B, then remove multiples of 1,000, change the other multiples of 500 to `11.00`, and add IDs 100001–100050 as `10.00,paid`. Send this twice at the same moment. One gets `201`, one `200`, with the same `id`. Expect `matched` 99,800, `mismatch` 100, `onlyA` 100, `onlyB` 50, and `duplicate` 0.

## Hints

- Group each file by ID before you compare anything.
- Think about how you can recognise two very large requests as the same one.

## Extra challenge

Compare files too large to hold in memory, using a fixed memory limit that you set and measure.
