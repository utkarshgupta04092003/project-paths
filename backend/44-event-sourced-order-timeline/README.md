# 44. Event-Sourced Order Timeline

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Rebuild order state from saved events and check that replay gives the same result.

## Sample setup

Use order events Placed, Paid, Packed, and Shipped.

## Build and check

1. Read the order after each event. Confirm that the shown status matches the event history.
2. Delete the test view and rebuild it from the saved events. It should still show Shipped.
3. Try to record Shipped before Packed on another order. Reject the change and keep its earlier state.

## Hints

- Keep event order within each order fixed.

## Extra challenge

Use snapshots to speed up replay and compare rebuilt results.
