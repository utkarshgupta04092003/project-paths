# 19. Price Change Audit

Keep a history of meaningful catalog price changes.

**Time:** about 12–17 hours

Before you start, you should know triggers and database transactions.

## What to build

- Write history with old and new cents, item ID and actor on change.
- Ignore writes to unrelated fields and no-op price updates.
- Ensure rollback restores catalog and history.
- Reject negative prices.

## Sample fixture

Item A starts at 500 cents under the name Bowl. Update name to Cup; set price to 550 as Kim; set same price as Jo; begin a transaction and set price to 620 as Lee, then roll back.

Download the starter data from [catalog.csv](catalog.csv).

## Build and check

1. Rename and confirm zero history rows.
2. Apply Kim's update and record one row A,500,550,Kim.
3. Apply Jo's update; history is still one row.
4. Roll back Lee's update; price remains 550 with one history row. Try -1 and confirm no change.

## Hints

- Keep history writes in the transaction that changes the product.

## Extra challenge

Add an as-of price query based on an explicit change sequence.
