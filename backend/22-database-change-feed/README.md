# 22. Database Change Feed

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Let clients read changes from a saved position and catch up after a restart.

## Sample setup

Use a catalog with three edits. Give each saved edit an increasing position.

## Build and check

1. Start at position zero and check that the client reads the three changes in order.
2. Stop the client after the second change, add another change, and resume from its saved position.
3. Pass a position older than the retained history. Tell the client to reload a full snapshot.

## Hints

- Save the change and the record update together.

## Extra challenge

Add a filter without making the client's replay position go backward.
