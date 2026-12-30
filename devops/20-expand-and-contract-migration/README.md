# 20. Expand and Contract Migration

Rename a customer database column while old and new app versions run together. It helps a team change stored data without closing the service: first add the new shape (expand), later remove the old (contract).

**Time:** about 14–19 hours

Before you start, you should know how to write database queries, use transactions (changes that all happen or none) and run several app copies.

## What to build

- Customers have `id` and `name`. The new column is `display_name`. The API offers `GET` and `PUT /customers/{id}` and `POST /customers`, using the field `displayName`. Success is 200 or 201, an empty name 400, an unknown ID 404.
- Build four versions:

| Version | Reads | Writes |
| :--- | ---: | ---: |
| V1 | name | name |
| V2 | name | both |
| V3 | display_name | both |
| V4 | display_name | display_name |

- Migration M1 adds optional `display_name` and makes `name` optional. M2 drops `name`.
- Each app copy records its version every 2 seconds. It is live if seen in the last 10 seconds. Only neighbouring versions may be live together.
- V2 and later need M1. `backfill` (filling the new column from the old) refuses while V1 is live. V3 cannot start while any row differs or is empty in the new column. M2 refuses while V1, V2 or V3 is live. After M2, only V4 starts.
- `status` shows live versions and the count of differing rows, including rows where the new column is empty.
- `backfill --batch 5` takes the next 5 differing or empty rows in ID order, can be rerun, and never overwrites a newer value with an older one. Test options: `--pause 10` waits between choosing rows and writing them; `--stop-after 1` ends after one batch.

## Sample data

IDs 1–12: Ari, Bo, Chen, Dana, Eli, Fatima, Gus, Hana, Ivo, Jun, Kim, Ari.

## Build and check

1. With V1 running, apply M1. V1 still reads Ari for 1. Backfill is refused. Start V2: it also reads Ari.
2. Through V2, rename 2 to `Bea` and create `Cam` (ID 13). Through V1, rename 13 to `Cam Lee`, rename 1 to `Asha`, and create `Dev` (ID 14). V2 reads Asha and Cam Lee. `status` shows 13 differing rows. V3 is refused.
3. Stop V1 and wait 10 seconds. Backfill with batch 5, `--pause 10` and `--stop-after 1`. During the pause, rename 3 to `Chitra` through V2. Afterwards 8 rows differ and both columns of 3 say Chitra. Run again: 8 rows copied. Once more: 0.
4. Start V3 beside V2. Rename 4 to `Dee` through V3 and 5 to `Elle` through V2: each version reads the other's change. V4 and M2 are refused. Stop V2, wait, start V4 and rename 6 to `Fay`; V3 reads Fay. M2 is refused. Stop V3, wait and apply M2. V4 reads Asha, Cam Lee and Dev, and creates `Zed` as ID 15. V3 refuses to start.

## Hints

- While V1 is live, which column holds the truth?
- A row whose new column is filled can still be stale.
- Can one statement both read the old value and write the new one?

## Extra challenge

Keep a script sending reads and writes to two copies throughout the upgrade, and show that it sees no error and no stale value.
