# 21. Parallel Download Queue

Build a tool that downloads a list of files, a few at a time, without leaving half files behind. It helps people fetch many items reliably.

**Time:** about 14–19 hours

Before you start, you should know HTTP, streaming (handling data in pieces), and concurrent tasks (several jobs in progress together).

## What to build

- `fetchq QUEUE --out DIR [--workers N] [--timeout S]` reads `URL NAME` lines. Defaults are 2 workers and 60 seconds.
- Before any request, reject names containing `/`, `\` or `..`, and repeated names, ignoring case.
- At most `N` transfers run at once. Start them in queue order. If `NAME` already exists, report `exists` and send nothing.
- Save to `NAME.part`; rename it only after all expected bytes arrive. Delete it on failure.
- Retry once, at once and in the same worker, for 503, `incomplete` (short body), `timeout` or `connection` errors. 404 is `missing` and is not retried.
- After all finish, print in queue order: `NAME: ok (B bytes)`, `ok after retry (B bytes)`, `missing`, `failed (REASON)` or `exists`. Then `S saved, F failed, E existing`; `missing` counts as failed.
- Exit with 0 if nothing failed, 1 otherwise, and 2 for bad usage or queue.

## Sample server

Write a local server that handles requests concurrently and logs each file request. With `--gates`, A and B wait until you visit `/open/A` or `/open/B`.

| Path `/files/` | Response |
| :--- | ---: |
| `A` | 100 letters `a` |
| `B` | 200 letters `b` |
| `C` | 503 once after server start, then 300 letters `c` |
| `D` | 404 |
| `E` | says 500 bytes, sends 50 and closes |
| `F` | empty, 0 bytes |

The queue has six lines, such as `http://127.0.0.1:8000/files/A A`.

## Build and check

1. Start the server with gates, then the tool with `--timeout 600`, so you have time to check. Only A and B are requested, and no final file exists.
2. Open B only. While A still waits, C (twice), D, E (twice) and F are handled in turn. Files B, C and F exist, and the tool is still running.
3. Open A. Expect exit code 1 and:

   ```text
   A: ok (100 bytes)
   B: ok (200 bytes)
   C: ok after retry (300 bytes)
   D: missing
   E: failed (incomplete)
   F: ok (0 bytes)
   4 saved, 2 failed, 0 existing
   ```

   The log has 8 requests. Run again: only D and E are requested, three times in total, ending `0 saved, 2 failed, 4 existing`.

4. Queue names `a` and `A`, or `../x`: exit code 2, no requests. With gates restarted, an empty output folder and `--workers 1 --timeout 2`, A gives `failed (timeout)`, B too, and C to F behave as before. Stop the server, use another empty folder and leave out `--timeout` (Windows can take about 2 seconds to refuse a connection): six `failed (connection)` lines, `0 saved, 6 failed, 0 existing`.

## Hints

- Let workers take jobs from one shared list.
- Store each result by queue position, then print at the end.

## Extra challenge

Resume a partial file with an HTTP range request (asking for the remaining bytes).
