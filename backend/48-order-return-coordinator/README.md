# 48. Order Return Coordinator

Build a service that returns items to stock and then refunds them with pretend money, even when a step fails. It helps a shop's support team finish every return exactly once.

**Time:** about 14–20 hours

Before you start, you should know how one service calls another, how an idempotency key (an ID that stops a repeat from acting twice) works, and how to use database transactions.

## What to build

- Run three parts: the coordinator, a stock service with `GET /stock`, and a fake refund service with `GET /refunds`. Both reads return `200`: stock shows `mug`; refunds shows `count` and `total`.
- `POST /returns` takes `returnId`, `purchaseId`, and `quantity`. Return `201` with `returnId`, `status`, and `history`. Return `400` for a quantity that is not a whole number above zero, and `404` for an unknown purchase.
- An identical repeat returns `200` with the current return. A reused `returnId` with other fields returns `409`. A quantity above what was bought, minus all earlier returns (even unfinished ones), returns `409` `quantity_exceeded`.
- Status moves from `stock_pending` to `refund_pending` to `completed`. `history` lists each status reached. Run steps at once; if one fails, stop there.
- `POST /returns/{returnId}/retry` continues from the unfinished step and returns `200`. `GET /returns/{returnId}` returns `200`. Unknown returns give `404`.
- The stock and refund services must apply each `returnId` only once.
- The refund service needs two test switches for its next call: fail before refunding, or refund and then reply with an error.
- Keep all three parts' data after restarts. Handle simultaneous requests safely.

## Sample data

Stock starts at 5 mugs. No refunds exist. Each mug costs 250.

| Purchase | Mugs bought |
| :--- | ---: |
| `p1` | 2 |
| `p2` | 3 |
| `p3` | 1 |
| `p4` | 2 |

## Build and check

Write each return as ID: purchase, quantity.

1. Succeed. Send `r1`: `p1`, 1. It is `completed` with all three statuses in history. Stock is 6; refunds are 1 and 250. Repeat it (`200`). Send `r2`: `p1`, 2, and get `409`; nothing changes.
2. Fail, then retry. Use the first switch and send `r3`: `p2`, 2. It is `refund_pending`; stock is 8, refunds still 1 and 250. Retry: `completed`, stock 8, refunds 2 and 750.
3. Lose a reply. Use the second switch and send `r4`: `p2`, 1. It is `refund_pending`, though refunds are already 3 and 1,000. Retry: `completed`; stock 9 and refunds unchanged.
4. Survive an outage. Stop the stock service and send `r5`: `p3`, 1. It is `stock_pending`. `r6`: `p3`, 1 gets `409`. Restart the coordinator, start stock, and retry `r5` twice at once. Stock is 10; refunds are 4 and 1,250. Then send `r7` and `r8` together, each `p4`, 2. One gets `201`, one `409`. Stock is 12; refunds are 5 and 1,750.

## Hints

- A failed reply does not tell you whether the work happened.
- Save that a return exists before calling any other service.

## Extra challenge

After five failed retries, move a return to manual review, where a person decides what happens next.
