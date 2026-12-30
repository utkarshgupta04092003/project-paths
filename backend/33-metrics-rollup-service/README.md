# 33. Metrics Rollup Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Combine measurements into time windows and handle late records.

## Sample setup

Use measurements 3 and 7 in minute 1, and 5 in minute 2.

## Build and check

1. Show a sum of 10 in minute 1 and 5 in minute 2.
2. Send a late measurement of 2 for minute 1 while corrections are allowed. Update only that minute's sum to 12.
3. Send it again with the same ID. Do not count it twice.

## Hints

- Keep the event time separate from the time it reaches the server.

## Extra challenge

Show totals at both one-minute and one-hour sizes.
