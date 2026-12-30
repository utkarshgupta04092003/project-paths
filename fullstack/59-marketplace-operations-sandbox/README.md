# 59. Marketplace Operations Sandbox

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Coordinate sellers, simulated payments, support cases, and stock across dashboards.

## Sample setup

Use two fake sellers, two items each, one buyer, and a simulated payment provider.

## Build and check

1. Place an order for items from both sellers and show each seller just their items.
2. Simulate one seller canceling. Update stock, the buyer's summary, and the test payment record.
3. Retry the cancellation after a failed response. Check that only one simulated refund and stock adjustment are recorded.

## Hints

- Share order IDs across views but keep seller permissions and item states explicit.

## Extra challenge

Add an issue queue that sends cases to the right seller or a support role.
