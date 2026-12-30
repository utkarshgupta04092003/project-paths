# 48. Order Return Coordinator

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Keep product, stock, and refund simulation steps in sync when one fails.

## Sample setup

Use a demo purchase for two items. Simulate a stock change and a refund for one item.

## Build and check

1. Start a return and show how each ordered step updates its status.
2. Make the refund step fail once. Retry without adding the item to stock twice.
3. Try to return all two items after one has already been returned. Reject the extra quantity without changing records.

## Hints

- Record how far each return went before starting the next step.

## Extra challenge

Add a manual review path for a failed step that cannot be retried safely.
