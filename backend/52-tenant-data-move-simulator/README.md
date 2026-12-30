# 52. Tenant Data Move Simulator

Build a service that moves one team's data from one storage partition (a separate store) to another while the team keeps working. It helps operators relocate a busy customer without losing records.

**Time:** about 14–20 hours

Before you start, you should know how to use two separate databases or files, copy data in batches, and handle writes that arrive during another task.

## What to build

- Make partitions `P1` and `P2`, and save which one holds each team. `GET /teams/{teamId}/summary` returns `200` with `partition`, record `count`, and amount `total`.
- `POST /teams/{teamId}/records` takes `id` and `amount` (a whole number above 0) and returns `201`. `PUT /teams/{teamId}/records/{id}` changes the amount and returns `200`. Return `400` for bad values, `404` for an unknown team or record, and `409` for a `POST` with an existing ID.
- `POST /moves` takes `teamId` and `to`, and returns `201` with `id` and `state: copying`. Return `400` if `to` is not the other partition, and `409` if that team has an unfinished move.
- `POST /moves/{id}/copy` takes `batchSize`, copies the next records in ID order, and returns `200` with `state` and `copied` (total so far). The state becomes `ready` when nothing remains. Writes during a move are saved in the source and must also reach the target.
- `POST /moves/{id}/switch` returns `200` with `state: done` if the move is ready and both copies match record by record. Otherwise return `409`. Then use the target. Keep old rows and lose no writes.
- `POST /moves/{id}/cancel` returns `200` with `state: cancelled` and removes the target copy. Copying or switching a cancelled move, or cancelling a done one, returns `409`.
- Saved moves and progress survive a restart.

## Sample data

Both teams start on `P1`. Write a reset script that restores this.

| Team | Record IDs | Amount |
| :--- | ---: | ---: |
| team-a | a-001 to a-100 | Same as the ID number |
| team-b | b-001 to b-050 | 10 each |

## Build and check

1. Start copying. Team A shows 100 records and total 5050; Team B shows 50 and 500. Move Team A to `P2` and copy 30. `copied` is 30. A second move for Team A, or an early switch, returns `409`.
2. Write during the move. Set `a-010` to 1000 and `a-050` to 500, then add `a-101` with 7. Restart. Copy until ready, then switch. Team A shows `P2`, 101, and 6497. Add `a-102` with 3: now 102 and 6500. `P1` still has 101 Team A rows. Team B is unchanged on `P1`.
3. Refuse a bad copy. Reset, start a move, and copy 1000. Delete `a-001` directly from `P2`. Switching returns `409`. Cancel. Team A shows `P1`, 100, and 5050, and `P2` has no Team A rows.
4. Stay busy. Reset and start a move. One script adds `a-101` to `a-300`, each with amount 1. Meanwhile another copies in batches of 10, then switches. Every add returns `201`. The final summary is `P2`, 300, and 5250.

## Hints

- Think about a write to a record that was already copied.
- A write could slip in between your final comparison and the change of partition.
## Extra challenge

Add a rollback after switching. Team A must return to `P1` with every change made on `P2`.
