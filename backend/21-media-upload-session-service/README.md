# 21. Media Upload Session Service

Build an API that receives a large file in numbered parts and joins them. It helps people on weak networks continue an upload instead of starting again.

**Time:** about 8–12 hours

Before you start, you should know how to send and receive raw bytes over HTTP, write files to disk, and compare two files byte for byte.

## What to build

- `POST /uploads` takes `fileName`, `size`, and `partSize` in bytes. Return `201` with `id`, `partCount`, and `status` set to `open`. Return `400` for a blank name, a `size` or `partSize` that is not a whole number from 1 to 1,000,000, or more than 100 parts. Every part has `partSize` bytes, except that the last one holds what is left.
- `PUT /uploads/{id}/parts/{number}` takes raw bytes. Parts may arrive in any order. Return `200` with `number` and `length`. Return `400` for a number outside 1 to `partCount`, or a wrong length. Save a part only when all its bytes have arrived.
- Sending a saved part again with the same bytes returns `200`. Different bytes return `409` (conflict) with `error` set to `part_conflict`.
- `GET /uploads/{id}` returns `200` with `status`, `received`, and `missing`. Both lists hold part numbers in rising order.
- `POST /uploads/{id}/complete` joins the parts and returns `200` with `status` set to `complete` and `size`. If parts are missing, return `409` with `error` set to `parts_missing` and the `missing` list. Repeated or simultaneous calls all return `200` and make one file. Later part uploads return `409` with `error` set to `upload_complete`.
- `GET /uploads/{id}/file` returns `200` with the file, or `409` before completion.
- Unknown IDs return `404`. Keep sessions and parts after a restart.

## Sample file

Write a script that creates `sample.bin` with 8,000 bytes. The byte at position `i`, counting from 0, has the value `i` modulo 251 (the remainder after dividing by 251). Use a `partSize` of 3,000.

| Part | First position | Length |
| :--- | ---: | ---: |
| 1 | 0 | 3000 |
| 2 | 3000 | 3000 |
| 3 | 6000 | 2000 |

## Build and check

1. Open a session. Create it for `sample.bin` and get `201` with 3 parts. The status shows nothing received and 1, 2, 3 missing. A `size` of 0 returns `400`. An unknown ID returns `404`.
2. Interrupt an upload. Send part 2, then part 1. For part 3, use a script that announces 2,000 bytes, sends 1,000, and closes the connection. Restart the server. The status is `open`, with 1 and 2 received and 3 missing. Completing returns `409` `parts_missing` listing 3. Downloading returns `409`.
3. Reject bad parts. Send part 2 again and get `200`. Send 3,000 zero bytes as part 2 and get `409` `part_conflict`. Send part 4 and get `400`. Send 3,000 bytes as part 3 and get `400`. Part 3 is still missing.
4. Finish. Send the correct part 3. Send two complete requests together. Both return `200` with size 8,000. The downloaded file matches `sample.bin` byte for byte. Sending part 2 now returns `409` `upload_complete`.

## Hints

- Write a part to a temporary place first. Move it into position only when it is whole.
- Think about what happens if the server stops while joining parts.

## Extra challenge

Expire sessions that stay open too long, and remove their saved parts. Let tests control the clock.
