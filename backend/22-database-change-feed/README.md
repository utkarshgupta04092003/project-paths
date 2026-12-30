# 22. Database Change Feed

Build an API for a small catalog that records every change in order. It helps another program keep its own copy up to date, even after it has been switched off.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, save two records in one database transaction (all are saved, or none), and write a small client program.

## What to build

- `PUT /items/{id}` takes `name` and `price`. Return `201` for a new item and `200` for an existing one. Return `400` for a blank name or a price that is not a whole number of 0 or more. `DELETE /items/{id}` returns `204`, or `404` if the item does not exist.
- Each real change gets the next `position`, starting at 1. A `PUT` with the same values creates no change. Save the item and its change together.
- `GET /changes?after=N&limit=L` returns `200` with `changes` above `after`, oldest first, plus `nextPosition` and `hasMore`. Each change has `position`, `type` (`upsert` or `delete`), `itemId`, and `item` (`null` for a delete). Defaults are `after` 0 and `limit` 100. `nextPosition` is the last position returned, or `after` if none.
- `POST /admin/trim` takes `through`, from 0 to the latest position, deletes changes up to it, and returns `200`. Positions are never reused.
- `GET /changes` returns `410` (gone) with `error` set to `reload_snapshot` if `after` is below the highest trimmed position. It returns `400` if `after` is not from 0 to the latest position, or `limit` not from 1 to 100.
- `GET /snapshot` returns `200` with all `items`, sorted by ID, and the `position` they match.
- Write a client that saves its copy and position in a file, and can stop after a chosen number of changes. On `410`, it replaces its copy with the snapshot.
- Keep everything after a restart.

## Sample edits

| Edit | Action | ID | Name | Price |
| :--- | ---: | ---: | ---: | ---: |
| E1 | put | a1 | Lamp | 20 |
| E2 | put | a2 | Chair | 45 |
| E3 | put | a1 | Lamp | 25 |
| E4 | delete | a2 | none | none |
| E5 | put | a3 | Desk | 90 |
| E6 | put | a4 | Rug | 30 |

## Build and check

1. Read changes. Make E1–E3 and get `201`, `201`, `200`. A new client reads positions 1, 2, 3. It holds Lamp at 25 and Chair at 45. Send E3 again. The snapshot position stays 3.
2. Resume. Delete the client file. Run the client and stop it after two changes: Lamp is 20, position is 2. Keep a copy of this file. Make E4 and get `204`. Restart the server and client. The client reads 3 and 4, then holds only Lamp at 25. Asking with `after=2&limit=1` returns position 3, `nextPosition` 3, and `hasMore` true.
3. Trim history. Make E5, which is position 5. Trim through 3. `after=2` returns `410`. `after=3` returns positions 4 and 5. `after=6` returns `400`.
4. Recover. Run the client with the copied file. It gets `410`, loads the snapshot, and holds a1 and a3 at position 5. Chair is gone. Make E6 and run it again. It receives only position 6.

## Hints

- Ask what a reader would miss if position 8 became visible before position 7.
- Make applying the same change twice harmless.

## Extra challenge

Let a client follow only items above a chosen price, without getting stuck on changes it skips.
