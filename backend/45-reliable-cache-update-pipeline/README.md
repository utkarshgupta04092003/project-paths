# 45. Reliable Cache Update Pipeline

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Keep cached views in sync with database updates and recover from missed messages.

## Sample setup

Use a cached book record named Draft title at revision 1.

## Build and check

1. Change the database to Final title at revision 2. Show how the cache learns about the new revision.
2. Stop the cache updater during another edit, then restart it. After catch-up, read the latest title.
3. Deliver the revision 2 update after revision 3. The title should not move backward.

## Hints

- Track the last applied revision in each cached record.

## Extra challenge

Change a related record and update the views that depend on it.
