# 35. Backup and Restore Verifier

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Restore a sample database and compare row counts and key totals.

## Sample setup

Use a demo database with five orders whose amounts total 500.

## Build and check

1. Create a backup and restore it into a separate test database.
2. Compare row counts, IDs, and the total. Report which checks matched.
3. Try a cut-short backup file. Stop with a clear error and keep the original database in place.

## Hints

- Verify the restore before calling the backup usable.

## Extra challenge

Keep a history of verification reports.
