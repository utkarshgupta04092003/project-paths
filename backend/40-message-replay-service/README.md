# 40. Message Replay Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Replay missed demo events from a saved position without redoing completed work.

## Sample setup

Use a stream containing Watered, Pruned, and Harvested for a sample garden plot.

## Build and check

1. Record a reader's position after Pruned.
2. Start a new reader run from that position and check that it receives Harvested.
3. Re-send Pruned with the same event ID. Confirm the finished pruning action is not counted again.

## Hints

- Save each finished action with the event ID used to start it.

## Extra challenge

Replay only one plot without changing positions for other readers.
