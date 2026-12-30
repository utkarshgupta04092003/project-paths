# 07. Reading Progress Sync API

Build an API that saves a reader's page in a book. It helps people who switch between a phone and a tablet without losing their place.

**Time:** about 6–10 hours

Before you start, you should know how to build a JSON API, save related changes in a database or file, and think about two requests that change the same record.

## What to build

- Set up reader `r1` and book `b1`, which has 300 pages. `GET /readers/{readerId}/books/{bookId}/progress` returns `200` with `page`, `revision`, and `deviceId`. A revision is a number that goes up with each saved change. Before any update, return page 0, revision 0, and a `null` device.
- `PUT` on the same path takes `updateId`, `deviceId`, `page`, and `baseRevision` (the revision the device last saw). An accepted update saves the page, adds 1 to the revision, and returns `200` with `page`, `revision`, and `deviceId`.
- Return `404` for an unknown reader or book. Return `400` if either ID in the body is empty, `page` is not a whole number from 1 to 300, or `baseRevision` is not a whole number of 0 or more.
- Make the `404` and `400` checks before the rules below.
- A repeat is an `updateId` that was already accepted. If all fields match, return `200` with the first response again and change nothing. If any field differs, return `409` (conflict) with `error` set to `update_id_reused`.
- For a new `updateId`, if `baseRevision` differs from the current revision, return `409` with `error` set to `stale`. Otherwise, if the page is lower than the saved page, return `409` with `error` set to `backward`. Both include the current `page` and `revision`. Rejected updates are not saved.
- Keep progress and accepted update IDs after a restart. When updates arrive together, check and save them one at a time.

## Sample updates

| Update ID | Device | Page | Base revision |
| :--- | ---: | ---: | ---: |
| u1 | phone | 12 | 0 |
| u2 | phone | 20 | 1 |
| u3 | tablet | 24 | 1 |
| u4 | tablet | 24 | 2 |
| u5 | phone | 18 | 3 |

## Build and check

1. Save progress. Read the start state: page 0, revision 0. Send u1 and get `200`, page 12, revision 1.
2. Settle a conflict. Send u2 and get page 20, revision 2. Send u3 and get `409` `stale` with page 20, revision 2. The tablet then sends u4 and gets `200`, page 24, revision 3.
3. Repeat updates. Send u2 again. It returns `200` with page 20, revision 2, as it did the first time. A read still shows page 24, revision 3. Send u2 with page 21 and get `409` `update_id_reused`.
4. Guard the saved page. Send u5 and get `409` `backward`. Send page 301 with a new ID and get `400`. Restart, then check for page 24, revision 3. At the same time, send `u7` (phone, page 30) and `u8` (tablet, page 35), both with base revision 3. Exactly one gets `200` with revision 4. The other gets `409` `stale`.

## Hints

- Ask what a device would do if it never received your response and sent the request again.
- The order of your checks matters. A retry of an old update must not look stale.

## Extra challenge

Add a separate reset request that lets a reader go back to an earlier page on purpose. Old updates from other devices must not undo it.
