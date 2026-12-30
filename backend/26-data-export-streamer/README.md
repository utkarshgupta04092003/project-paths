# 26. Data Export Streamer

Build an API that sends a large order list as CSV (comma-separated text) while still reading it. It helps a shop download big reports without filling the server's memory.

**Time:** about 7–11 hours

Before you start, you should know how to stream an HTTP response (send it in pieces), read a database or file in batches, and detect a closed connection.

## What to build

- `GET /exports/orders.csv` returns `200`. The first line is `id,date,amount`, followed by one line per order, in rising ID order. With no orders, send only the header.
- Read at most 1,000 orders at a time. Send each batch before reading the next.
- Each response has an `X-Export-Id` header. `GET /exports/{id}` returns `200` with `status` (`running`, `completed`, or `cancelled`) and `rowsRead` (orders fetched from storage). Return `404` for an unknown ID.
- When a client disconnects, within 1 second mark its export `cancelled` and stop reading.
- Allow at most 2 running exports. A third gets `429` (too many requests). Finished and cancelled exports free their place.
- Records of past exports need not survive a restart. After one, no export counts as running.
- Add a test setting that waits a chosen number of milliseconds before each batch.

## Sample orders

Generate orders with ID `i` from 1 to 100,000:

| Field | Rule |
| :--- | ---: |
| `id` | `i` |
| `date` | 2025-01-01 plus `(i − 1) mod 365` days |
| `amount` | `((i × 37) mod 10000) + 1` |

Here `mod` means the remainder after division. Amounts are whole numbers.

## Build and check

1. Export everything. Set no delay. The file has 100,001 lines. The first order is `1,2025-01-01,38` and the last is `100000,2025-12-21,1`. The amounts add up to 500,050,000. The status is `completed` with 100,000 rows read.
2. Prove it streams. Set a 100 ms delay. The first order line reaches your client within 1 second. The whole export takes at least 10 seconds.
3. Disconnect. Keep the delay. Start an export, read a few lines, and close the connection. After 1 second the status is `cancelled` and `rowsRead` is below 100,000. Two seconds later it has not changed.
4. Limit and release. Keep the delay. Start two exports and keep both reading. A third returns `429`. Close one, wait 1 second, and start another: it returns `200`. Restart the server and start an export: it returns `200`. `GET /exports/nope` returns `404`.

## Hints

- Some clients and proxies collect the whole response before showing it. Test with one that prints as data arrives.
- A slow client should slow down your reading too. Check what your write call tells you.
- Release the export's place on every way out, including errors.

## Extra challenge

Add `from` and `to` date filters, and report how many rows matched.
