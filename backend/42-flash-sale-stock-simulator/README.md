# 42. Flash Sale Stock Simulator

Build an API that sells a small stock of shirts to many buyers at once. It helps a shop run a sale without selling a shirt it does not have.

**Time:** about 12–16 hours

Before you start, you should know how database transactions or locks (ways to make several changes as one safe step) work, how to run two copies of a server, and how to send many requests together.

## What to build

- Start with 10 shirts. A hold reserves one shirt for one buyer for 300 seconds. `GET /stock` returns `200` with `total`, `held`, `sold`, and `available`.
- `POST /holds` takes a non-empty `buyerId` (otherwise `400`). Return `201` with `holdId`, `buyerId`, and `expiresAt`. A buyer with a live hold gets `200` with that same hold. A buyer who already bought gets `409` `already_bought`. Otherwise, with no stock available, return `409` `sold_out`.
- `POST /holds/{holdId}/confirm` buys the shirt and returns `200`. Repeating it returns `200` and sells nothing more.
- `DELETE /holds/{holdId}` releases a hold and returns `204`, also when repeated. Deleting a confirmed hold returns `409`.
- A hold expires when the time reaches `expiresAt`. Its shirt becomes available at once. Confirming an expired or released hold, or deleting an expired one, returns `410` (gone). Unknown hold IDs return `404`.
- Two server copies must share the same data, so limits hold across both. Keep everything after a restart.
- Let tests set and freeze the current time. Both copies must read the same test time.

## Sample buyers

| Buyers | Used in |
| :--- | ---: |
| `b01`–`b20` | Step 1 |
| `b21`, `b22` | Steps 2 and 3 |
| `c01`–`c20` | Step 4 |

## Build and check

1. Rush the sale. At 12:00:00, send holds for `b01`–`b20` at once. Exactly 10 get `201` and 10 get `409`. Call the winning holds H1–H10. Confirm H1 and H2, then H1 again. All return `200`. Stock shows held 8, sold 2, available 0.
2. Retry and release. H3's buyer asks again and gets `200` with H3. H1's buyer gets `409` `already_bought`. Delete H3 twice and get `204` both times. At 12:02:00, `b21` gets `201`, expiring at 12:07:00. Stock shows held 8, sold 2, available 0.
3. Test the deadline. At 12:04:59, confirm H4 and get `200`. At 12:05:00, confirm H5 and get `410`. Stock shows held 1, sold 3, available 6. Then `b22` and H5's buyer each get `201` with new holds. Stock shows held 3, sold 3, available 4.
4. Restart and use two copies. Stock is unchanged. Set the time to 12:10:00. All holds have expired: held 0, sold 3, available 7. Send `c01`–`c20` at once, half to each copy. Exactly 7 get `201` and 13 get `409`. Stock shows held 7, sold 3, available 0.

## Hints

- Reading the count and then writing it in two separate steps leaves a gap.
- You may not need a timer. Ask what each request should count at the current time.

## Extra challenge

Add a waiting line for buyers who were refused. Offer each freed shirt to the next buyer in order.
