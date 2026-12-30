# 34. Outbox Event Publisher

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Save a data change and its event together so the event can be sent later.

## Sample setup

Use an order record and a matching Order placed event.

## Build and check

1. Save the order and a pending event as part of the same database change.
2. Stop the publisher after saving. Restart it and check that the pending event is sent.
3. Send the same event again during a simulated failure. Check that the test reader handles it once.

## Hints

- Give each saved event a stable ID and track when it is published.

## Extra challenge

Check that events for the same order arrive in the expected order.
