# 53. Field Survey Offline Sync

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Record survey answers on several offline devices and merge their changes.

## Sample setup

Use two offline devices and three synthetic survey records. Both devices edit one answer.

## Build and check

1. Record and edit answers offline. Show which changes are waiting to sync.
2. Reconnect both and preserve the records where changes do not overlap.
3. For the shared answer, show both versions and let a reviewer decide. Check that the result reaches both devices.

## Hints

- Give each answer an ID and include the version each device started from.

## Extra challenge

Compare performance with several hundred records awaiting sync.
