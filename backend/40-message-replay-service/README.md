# 40. Message Replay Service

Build a service that keeps garden events and lets readers replay them from a saved position. It helps a tally app catch up after being offline, without counting work twice.

**Time:** about 10–14 hours

Before you start, you should know how to build a JSON API, save several changes in one step, and think about crashes and repeated messages.

## What to build

- `POST /events` takes `eventId`, `plot`, and `type` (`watered`, `pruned`, or `harvested`). Return `201` with `position`, starting at 1 and going up by 1. An empty field or unknown type returns `400`.
- A repeated `eventId` with the same data returns `200` with its first position. With different data it returns `409`. Neither adds an event.
- `POST /readers/{readerId}/run` takes `maxEvents`, a whole number above zero. It reads events after the reader's position, in order. A new reader starts at 0.
- For a new event ID, add 1 to that reader's tally for the plot and type. Skip IDs this reader has finished. Either way, move its position forward. Return `200` with `delivered` (positions read), `applied`, `skipped`, and `position`.
- `GET /readers/{readerId}` returns `200` with `position` and `tallies`.
- `PUT /readers/{readerId}/position` takes `position`, from 0 to the latest event, and returns `200`. Other values return `400`. Moving back keeps tallies and finished IDs.
- Invalid `maxEvents` returns `400`. Keep everything after a restart. Runs at the same time must not count an event twice.
- For testing, a run accepts `failAt`: it returns `500` before saving anything for that position. Earlier events stay saved.

## Sample events

| Event ID | Plot | Type | Post it in |
| :--- | ---: | ---: | ---: |
| e1 | north | watered | Step 1 |
| e2 | north | pruned | Step 1 |
| e3 | north | harvested | Step 1 |
| e4 | south | watered | Step 4 |

## Build and check

1. Read part way. Post e1 to e3, at positions 1 to 3. Run `r1` with `maxEvents` 2: delivered 1 and 2, applied 2, position 2. North shows watered 1, pruned 1, harvested 0.
2. Resume. Restart, then run `r1` with `maxEvents` 10: delivered 3, position 3. Run again: nothing is delivered.
3. Replay. Post e2 again and get `200`, position 2. Post it as `watered` and get `409`. Set `r1` to position 1 and run with `maxEvents` 10. Delivered 2 and 3, applied 0, skipped 2. Each north tally stays 1. Setting position 9 returns `400`.
4. Crash and race. Post e4, at position 4. Run `r2` with `maxEvents` 10 and `failAt` 3: get `500`. Its position is 2. Restart and run it again: delivered 3 and 4. North has 1 of each type, and south has watered 1. `r1` is still at 3. Send five runs with `maxEvents` 10 for a new reader `r3` together. Their `applied` values add up to 4, and `r3` ends at position 4.

## Hints

- The tally, finished ID, and new position belong together. Think about a crash between any two.
- A reader's position and its finished IDs answer different questions.

## Extra challenge

Replay one plot only, without changing any reader's saved position.
