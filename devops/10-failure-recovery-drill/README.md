# 10. Failure Recovery Drill

Run a small order system, break it on purpose, and recover without losing or repeating orders. It helps a team practise before a real outage.

**Time:** about 25–40 hours

Before you start, you should know how to use transactions (changes that all happen or none), run several services, and read logs.

## What to build

- Run two API copies behind a load balancer (a request sharer), one worker and one data store that saves to disk.
- `POST /orders` with `orderId` and `qty` (1–10) saves before returning 202. The same order again returns 200; the same ID with another quantity returns 409. Empty ID or bad quantity gets 400; an unavailable store gets 503.
- `GET /orders/{id}` returns 200 with `waiting` or `done`, or 404. `GET /summary` returns 200 with `accepted`, `done`, `ledgerLines` and `totalQty`.
- The worker spends 20 ms per order, then saves `done` and one ledger line (permanent record) together. `totalQty` adds ledger quantities.
- APIs offer `/health` (alive) and `/ready` (store reachable; otherwise 503). The worker offers `/health`. It survives a store outage.
- A supervisor restarts crashed processes within 10 seconds, but leaves deliberately stopped ones alone.
- A separate monitor checks APIs, worker and store (through `/ready`) every second. Three failures in a row log one `DOWN`; the next success logs `UP`.

## Sample load

Send `O-0001` to `O-0600`, 10 new orders per second. Quantity cycles 1, 2, 3, 4, 5. Retry each failed or unanswered order every second until it gets 200 or 202. A finished drill shows 600 accepted, 600 done, 600 ledger lines and total quantity 1800.

## Build and check

Empty the store before each load run.

1. Run without faults and get the finished totals. Post `O-0001` quantity 1: 200. Quantity 2: 409. A new ID with quantity 11: 400, and reading it gives 404. Totals do not change.
2. At second 20, kill one API. It returns, and totals finish correctly. In a new run, set a one-time test switch that crashes the worker just before saving `O-0100`. It restarts and totals are correct.
3. Stop the store at second 20 and start it at 50. New posts get 503, API health stays 200 and readiness is 503. The monitor logs store `DOWN` within 5 seconds, then `UP`. Totals finish correctly. In another run, disable worker restarts and kill it at 20. It is reported `DOWN` within 5 seconds; accepted rises but done does not. Start it at 40: it catches up.
4. At second 30, kill every system process at once, but not the load sender. Restart the system. Every previously accepted ID still exists, and totals finish correctly. Write a runbook (repair instructions) for each failure: signs, checks, repair and proof of recovery. Follow it once without improvising, and record detection time, recovery time and lost orders (zero).

## Hints

- A lost reply does not mean the order was not saved.
- Where can the worker crash between doing and recording work?

## Extra challenge

Let a second worker join, and prove both never add ledger lines for one order.
