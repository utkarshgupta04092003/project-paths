# 19. Resumable API Exporter

Build a tool that downloads all records from a paged web API (a service that returns a list in parts) and continues safely after a crash. It helps people export large data sets.

**Time:** about 13–18 hours

Before you start, you should know HTTP requests and status codes, JSON, and writing files by byte position.

## What to build

- `export --url URL --out FILE [--fake-clock] [--crash-after N]` requests `/items`, then `/items?cursor=X` while the reply's `next` is not `null`.
- Append records as NDJSON (one compact JSON object per line, `id` then `name`), with LF on every system. Skip IDs already saved.
- `FILE.ckpt` stores the next cursor, saved byte count and `done`. Create it before the first write. After each page, flush the data, then replace the checkpoint through a temporary file.
- On start, cut the output back to the saved bytes. A shorter output is an error. If done, send nothing. Never use an existing output without a checkpoint.
- For 429, wait the `Retry-After` seconds. For 503 or no connection, wait 1, 2, then 4 seconds. Allow three retries per page. `--fake-clock` prints `wait Ns` without sleeping.
- `--crash-after N` stops after writing the Nth page of this run, before its checkpoint.
- Print `fetched CURSOR: K new` (first cursor `start`), ending `done: T records`.
- Exit with 0 when done; 2 for usage or a missing checkpoint; 3 for a short output, other status or bad reply; 4 when retries run out; 5 for the planned crash.

## Sample server

Write a local server that replies `{"items":[...],"next":...}` and logs each request. "Once" means only the first request since the server started. `--fail p9` makes `p9` always answer 503.

| Cursor | Items (`id name`) | Next | Fault |
| :--- | ---: | ---: | ---: |
| start | 1 ant, 2 bee | k7 | none |
| k7 | 3 cat, 4 cow | m2 | 429 once, `Retry-After: 2` |
| m2 | 4 cow, 5 dog, 6 eel | p9 | none |
| p9 | none | q4 | none |
| q4 | 7 elk, 8 emu, 9 fox | z1 | 503 once |
| z1 | 10 gnu, 11 hen, 12 yak | null | none |

## Build and check

1. Request `/items` and `/items?cursor=k7` by hand: you get 200, 429, then 200 on retrying. Restart the server.
2. Export with `--fake-clock`. New counts are 2, 2, 2, 0, 3, 3, with `wait 2s` before `k7` and `wait 1s` before `q4`. The file is 267 bytes, IDs 1–12 once each. Run again: `done: 12 records`, no requests.
3. Delete both files, restart the server, add `--crash-after 2`: exit code 5, four lines (88 bytes), checkpoint at `k7` with 44 bytes. Run normally: the final file matches step 2.
4. Delete both files and start with `--fail p9`: waits include 1, 2, 4 at `p9`, exit code 4, checkpoint at `p9` with 132 bytes. Restart normally and run: 267 bytes. Remove the last output line and run: exit code 3.

## Hints

- Ask what is on disk if the program stops between any two writes.
- Rebuild the set of saved IDs from the kept output.

## Extra challenge

Honour a `Retry-After` header written as a date.
