# 44. Offline Inventory Walkthrough

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Let workers count items offline and resolve edits after devices sync.

## Sample setup

Use two devices and one test branch with ten notebooks recorded in stock.

## Build and check

1. Save a shelf count of eight while offline and show it as waiting to sync.
2. Reconnect and check that the count appears for a reviewer with its original device time.
3. Log a second offline count of nine against the same record. Show both counts for review.

## Hints

- Give each offline entry a local ID and the revision it was based on.

## Extra challenge

Let staff download an entire branch checklist for offline work.
