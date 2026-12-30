# 60. Order Processing Reliability Lab

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Tie together stock, simulated payments, and fulfillment while testing partial failures.

## Sample setup

Use a fake shop with five items in stock and stand-ins for payment and shipping.

## Build and check

1. Place a valid order and show its state from stock hold through simulated fulfillment.
2. Make the simulated payment fail. Check that the stock hold is released and no shipment is made.
3. Make shipping time out after it accepts work. Retry without creating a second shipment.

## Hints

- Save each step with the order ID and make any repeated action safe.

## Extra challenge

Run a set of failure scenarios and show their final stock, payment, and shipment records.
