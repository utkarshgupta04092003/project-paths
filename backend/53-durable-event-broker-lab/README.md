# 53. Durable Event Broker Lab

Build a small event broker: a server that stores messages so several readers can process them at their own pace. It helps a shop's services catch up after one of them, or the broker, stops.

**Time:** about 14–22 hours

Before you start, you should know how to append to and read from a file, what it means to force data to disk, and how to protect shared data from parallel requests.

## What to build

- Keep events in your own append-only file (you only add to its end). `POST /streams/{stream}/events` takes a non-empty `eventId` and `data`. Return `201` with `offset`, the event's position in its stream, starting at 1. Return `400` if either is empty.
- Repeating an `eventId` in a stream with the same data returns `200` with the first offset. Different data returns `409`.
- `PUT /streams/{stream}/readers/{reader}` creates a reader with `committed: 0` and returns `201`. If it exists, return `200` with its position.
- `GET /streams/{stream}/readers/{reader}/events?limit=N` returns `200` with `events` after the committed offset, oldest first. Each has `offset`, `eventId`, and `data`. `limit` is 1–100, default 10, else `400`. Unknown readers get `404`. Reading does not move the position.
- `PUT /streams/{stream}/readers/{reader}/position` takes `offset` and returns `200` with `committed`. Below the current position returns `409`. Above the last event returns `400`. The same value changes nothing.
- Answered writes survive a forced process kill. On startup, discard an incomplete last record in the file.

## Sample messages

Publish these to stream `orders`.

| Event ID | Data |
| :--- | ---: |
| e1 | order 1 placed |
| e2 | order 2 placed |
| e3 | order 1 paid |
| e4 | order 1 packed |
| e5 | order 2 cancelled |

## Build and check

1. Publish. Create readers `a` and `b`; each gets `201`. Publish all five and get offsets 1–5. Send `e3` again and get `200`, offset 3. Send `e3` with other data and get `409`.
2. Track readers. `a` reads with limit 3, then commits 3. `b` reads with limit 1, then commits 1. Kill the broker and restart. `a` receives offsets 4–5. `b` receives 2–5.
3. Redeliver. `b` reads one event, `e2`, but does not commit. Kill and restart. It receives `e2` at offset 2 again. Commit 2. Committing 1 returns `409`; committing 6 returns `400`.
4. Damage and load. Stop the broker and add half a record to the end of the file. Restart: `a` still receives only 4 and 5. Publish `e6`, get offset 6, and restart again: `a` receives 4–6. Publish `c1` to `c100` at the same time; they get offsets 7–106, each once. A new reader `c` receives 1–100, commits 100, then receives 101–106.

## Hints

- How will startup tell a whole record from a cut one? A length or end marker can help.
- A write call returning does not always mean the data is on disk.
- A reader commits after its work is done, so it may see an event twice.

## Extra challenge

Delete old events under a size limit. Tell a reader whose position is too old that it has missed data, and where it can restart.
