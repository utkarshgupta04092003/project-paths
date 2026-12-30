# 57. Streaming Analytics Pipeline

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Report live totals while handling duplicate and late events.

## Sample setup

Stream sample orders with a time, region, event ID, and amount. Use one-minute windows.

## Build and check

1. Show counts and totals by region as events arrive.
2. Send an order after its minute ends but before the late-data cutoff. Update that minute.
3. Send a duplicate and then one order past the cutoff. Handle both using the written rules.

## Hints

- Use the time on the event to group it and record when it arrived separately.

## Extra challenge

Compare the live report with a daily file built from the same data.
