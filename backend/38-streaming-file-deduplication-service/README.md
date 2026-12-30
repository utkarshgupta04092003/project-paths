# 38. Streaming File Deduplication Service

Build a file service that stores identical contents only once, and frees the space when nothing uses it. It helps a study group share files without filling the disk with copies.

**Time:** about 10–14 hours

Before you start, you should know how to upload and download raw bytes over HTTP, read data a piece at a time (streaming), and calculate a hash (a short fingerprint of data).

## What to build

- `POST /files?name=…` takes the file's bytes as the body. Return `201` with `fileId`, `name`, `size`, `sha256`, and `duplicate`. Return `400` for a blank name or empty body. Each upload gets a new file record, even with a repeated name.
- `duplicate` is `true` when the upload reuses saved content. Reuse only when the bytes are exactly the same. Never hold a whole file in memory.
- `GET /files/{fileId}` returns `200` with the exact bytes. `DELETE` on that path removes only that file record and returns `204`. Both return `404` for an unknown or deleted ID.
- `POST /cleanup` removes saved contents that no file record uses. It returns `200` with `removed`, the number of contents removed.
- `GET /stats` returns `200` with `files` (records), `contents` (saved copies, used or not), and `storedBytes` (their total size).
- An upload that ends early creates no record and no saved content. Remove its partial data by the next server start.
- Keep records and contents after a restart.

## Sample files

Make these with a script. Each is exactly 100,000 bytes, with no line breaks.

| File | Contents |
| :--- | :--- |
| A | the letter `a`, 100,000 times |
| B | an exact copy of A |
| C | `a` 99,999 times, then `b` |
| D | the letter `z`, 100,000 times |

## Build and check

1. Store. Upload A, B, and C. `duplicate` is `false`, `true`, `false`. Stats show 3 files, 2 contents, 200,000 bytes. Each download matches its original. An empty upload returns `400`.
2. Delete one copy. Delete A and get `204`. Deleting or reading it again returns `404`. B still downloads. Cleanup removes 0.
3. Free space. Delete B. Stats show 1 file and 2 contents. Cleanup removes 1. Stats show 1 file, 1 content, 100,000 bytes. C still downloads. Upload A again: `duplicate` is `false`, and stats show 2, 2, 200,000.
4. Interrupt. Upload D, declaring a `Content-Length` of 100,000 but closing the connection after 40,000 bytes. Stats stay the same. Restart and check that no partial data remains. Upload all of D: `duplicate` is `false`, and stats show 3 files, 3 contents, 300,000 bytes.

## Hints

- Keep file records separate from saved content.
- You know the hash only after reading everything, so where do the bytes go meanwhile?
- Do not treat partly written data as ready.

## Extra challenge

Handle two uploads of the same new file at the same moment, so only one content is saved.
