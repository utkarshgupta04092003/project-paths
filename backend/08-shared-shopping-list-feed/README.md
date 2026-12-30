# 08. Shared Shopping List Feed

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Send list changes to clients as they happen.

## Sample setup

Start with Milk on a list. Open two clients subscribed to that list.

## Build and check

1. Add Bread and check that both clients receive the new item.
2. Mark Milk done and check that clients see the event after the Bread event.
3. Disconnect one client, remove Milk, and reconnect it. Check that it catches up.

## Hints

- Give each event a position the client can remember.

## Extra challenge

Let several lists share the server without mixing their updates.
