# 18. Stock Cost by Receipt Age

Assign the oldest remaining stock cost to outbound orders.

**Time:** about 12–17 hours

Before you start, you should know running totals and integer money.

## What to build

- Order transactions by sequence.
- Consume receipt quantities in arrival order.
- Split a sale across receipts when needed.
- Reject an oversell without changing stock.
- Keep amounts in cents.

## Sample fixture

One SKU. Sequence: receive 3 at 200; receive 4 at 250; sell 5; sell 3; receive 1 at 300; sell 2.

Download the starter data from [stock.csv](stock.csv).

## Build and check

1. Verify that the first two transactions create 7 units worth 1600 cents.
2. Cost the first sale at 1100 cents and leave 2 units worth 500 cents.
3. Reject the sale of 3 and leave 2 units worth 500 cents.
4. Process the final receipt and sale: the final sale costs 500 cents, and one unit worth 300 cents remains.

## Hints

- Record how much each sale consumed from each receipt so costs can be traced.

## Extra challenge

Add a second SKU and compute gross margin by month.
