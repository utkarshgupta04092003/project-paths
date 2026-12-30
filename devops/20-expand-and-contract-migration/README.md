# 20. Expand and Contract Migration

Rename a customer field safely while old and new app builds overlap.

**Time:** about 14–19 hours

Before you start, you should know migrations and basic schemas.

## What to build

- Add the new field as optional.
- Allow the bridge build to read either field and write both.
- Backfill safely after old writers stop.
- Remove the old field only after bridge instances are replaced.

## Sample fixture

Start with customer X display name Ari in the old column. Old build changes X to Bea; bridge adds customer Y as Cam; final build reads only the new column.

## Build and check

1. Apply the additive migration and verify the old build still reads Ari.
2. Have the old build update X before backfill; the bridge reads Bea from the old column. Create Y through the bridge and see Cam in both columns.
3. Drain old writers and backfill: the new column contains Bea and Cam. Rerun without changing either.
4. Replace bridge instances, verify the final build reads both names, then drop the old column.

## Hints

- Specify which app versions are supported after each migration.

## Extra challenge

Add an automated gate to detect old instances before contraction.
