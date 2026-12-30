# 51. High-Volume Leaderboard Service

Build an API that collects points and ranks players. It helps a game club show a fair scoreboard while many scores arrive at once.

**Time:** about 12–18 hours

Before you start, you should know how to make several database or file changes succeed or fail together, send requests from parallel workers, and use a sorted index or sorted collection.

## What to build

- `POST /scores` takes `eventId`, `playerId`, and `points`, a whole number from 1 to 1000. It adds the points and returns `201` with `playerId` and the new `score`. A player is created by their first accepted event. Return `400` for an empty ID or invalid points.
- An `eventId` counts once. Sending it again with the same fields returns `200` with the first response. With different fields, return `409` (conflict).
- `GET /leaderboard?limit=N` returns `200` with `entries`, each holding `rank`, `playerId`, and `score`. Higher scores come first. Ties are ordered by `playerId`, A to Z. Ranks are 1, 2, 3 and so on, with no shared numbers. `limit` defaults to 10. Return `400` unless it is from 1 to 100.
- `GET /players/{playerId}/rank` returns `200` with `rank` and `score`, or `404` for an unknown player.
- Once an update is answered, it must survive a restart. Parallel updates must not overwrite each other.

## Sample scores

Generate 1,000 players, `p0001` to `p1000`. For player number `n`, send one event with ID `seed-n` and `n` points. So `p0007` starts with 7.

Then use these two events to make ties.

| Event ID | Player | Points |
| :--- | ---: | ---: |
| t1 | p0990 | 10 |
| t2 | p0998 | 2 |

## Build and check

1. Load and rank. Send the 1,000 seed events. The top ten are `p1000` down to `p0991`, with scores 1000 down to 991. A limit of 101 returns `400`. The rank of `nobody` returns `404`.
2. Break ties. Send `t1` and `t2`. Three players now have 1000. Ranks 1–3 are `p0990`, `p0998`, `p1000`. Rank 4 is `p0999` (999). Ranks 5–10 are `p0997` down to `p0992`. Read twice and compare.
3. Repeat safely. Send `t1` again and get `200` with score 1000. Send `t1` with 11 points and get `409`. Send a new event with 0 points and get `400`. The top ten does not change.
4. Add pressure. Run 10 workers, each sending 100 one-point events for `p0001`, all with different IDs. `p0001` ends at exactly 1001 and rank 1. Send the same 1,000 events again; each returns `200`. Restart. The top ten starts `p0001`, `p0990`, `p0998`, `p1000`, `p0999`, and ends with `p0993`.

## Hints

- Ask what happens if the server stops after saving an event ID but before adding its points.
- Sorting every player on every read gets slow as the board grows.
- "Read the score, add, write it back" is risky with two workers.

## Extra challenge

Add a weekly board that starts empty each Monday at 00:00 UTC. Let tests set the current time, and check that the all-time board stays unchanged.
