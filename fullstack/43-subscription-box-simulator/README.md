# 43. Subscription Box Simulator

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Manage future orders, swaps, pauses, and test payment events.

## Sample setup

Use one demo subscriber and boxes scheduled for May and June. Start with two items in each box.

## Build and check

1. Swap one item in May before its deadline and check the next box preview.
2. Pause June and check that no June checkout is simulated.
3. Replay the same May payment event and check that the app creates one order.

## Hints

- Keep the box state and payment event ID so a retry can reuse the existing result.

## Extra challenge

Let users skip one month without pausing the subscription.
