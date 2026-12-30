# 17. Inventory Movement Ledger

Build an API that records every stock change and works out what is on the shelf. It helps a school shop explain why a count is what it is.

**Time:** about 8–11 hours

Before you start, you should know how to build a JSON API, use database transactions (changes that succeed or fail together) or a similar tool, and send requests at once.

## What to build

- The items `notebook` and `pen` start with no movements. `POST /items/{item}/movements` takes `movementId`, `type` and `quantity`. It returns `201` with these fields, `seq` (1, 2, 3 and so on for each item) and `stockAfter`.
- `receive` adds a whole quantity above 0. `remove` subtracts a whole quantity above 0. `correct` adds a whole quantity that may be negative but not zero, and also needs a non-blank `reason`.
- Stock is the sum of all saved movements. Movements are never edited or deleted.
- Return `404` for an unknown item and `400` for invalid fields. If a movement would make stock negative, return `409` with `error` `insufficient_stock` and the current `stock`. Save nothing.
- A `movementId` is unique within an item. Repeating a saved one with identical fields returns `200` with the first reply. Changed fields return `409` with `error` `id_reused`. Make these checks before the stock check.
- `GET /items/{item}/stock` returns `200` with `stock` and `movementCount`. `GET /items/{item}/movements` returns `200`, ordered by `seq`.
- Keep movements after a restart. Changes that arrive together must never make stock negative.

## Sample movements

All are for `notebook`.

| Movement ID | Type | Quantity | Reason |
| :--- | ---: | ---: | ---: |
| m1 | `receive` | 10 | none |
| m2 | `receive` | 6 | none |
| m3 | `remove` | 4 | none |
| m4 | `correct` | -2 | Two damaged |
| m5 | `remove` | 11 | none |

## Build and check

1. Record movements. Send m1, m2 and m3. `stockAfter` is 10, 16 and 12, and `movementCount` is 3.
2. Correct. Send m4 and get stock 10. The list still shows the first three movements unchanged.
3. Reject and repeat. Send m5 and get `409` `insufficient_stock` with stock 10. Count stays 4. Repeat m3: get `200` with `stockAfter` 12, while current stock stays 10. Send m3 with quantity 5 and get `409` `id_reused`. With new IDs, a `remove` of 0 returns `400`, and a `correct` of -11 with a reason returns `409`.
4. Restart and crowd. Stock is still 10. Send 15 removals of 1 at once, each with a new ID. Exactly 10 return `201` and 5 return `409`. Stock is 0 and count is 14. Add up the listed changes to confirm 0. `pen` still has stock 0 and count 0.

## Hints

- Think about two removals that both see the last notebook.
- A saved running total is fine if it changes together with the movement and can be checked against the list.

## Extra challenge

Add storage rooms and a transfer that moves stock between two rooms as one change.
