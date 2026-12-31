# 14. JSON Event Unpacker

Build a loader that turns nested order messages into clean item rows that SQL can total. It helps a small shop get sales figures from messy messages sent by its web shop.

**Time:** about 9–13 hours

Before you start, you should know SQL joins and grouping, and JSON (text made of named fields, lists and nested objects).

## What to build

Store each raw line with its line number, then unpack it with your database's JSON functions. Apply these rules in order:

- A line is **bad** if it is not valid JSON, if `event_id` or `order_id` is not non-empty text, if `version` is not a whole number of 1 or more, or if `items` is present and is neither a list nor `null`.
- Among good lines, a repeated `event_id` is a **duplicate**: keep the first.
- For each order, only the highest `version` counts. On a tie, the earliest line wins.
- If the winning event has no `items`, `null`, or `[]`, the order is **empty**.
- A valid item has a non-empty text `sku` (product code), a whole-number `qty` of 1 or more, and whole-number `cents` (unit price) of 0 or more. Text such as `"4"` is not a number.
- Record each rejected item with its event ID, position (starting at 1) and first failing field, checked as `sku`, `qty`, `cents`.
- Loading the same files again changes nothing.

Report each order's state (`has items`, `empty`, or `all rejected`), and units and money (qty × cents) per SKU.

## Sample data

Files: [events.ndjson](events.ndjson) (18 lines, one JSON message each) and [more.ndjson](more.ndjson) (2 lines, for step 4). Three typical lines:

```json
{"event_id":"E01","order_id":"O1","version":1,"items":[{"sku":"PEN","qty":2,"cents":150},{"sku":"PAD","qty":1,"cents":400}]}
{"event_id":"E03","order_id":"O3","version":1,"items":[{"sku":"INK","qty":0,"cents":500},{"sku":"PAD","qty":3,"cents":400}]}
{"event_id":"E04","order_id":"O4","version":1}
```

## Build and check

1. Load `events.ndjson`. Expect 3 bad lines (8, 13, 15), 1 duplicate (line 6), and 14 events.
2. Pick winners. Expect 10 orders and 4 replaced events: E01, E04, E10, E17.
3. Unpack. Expect 9 valid item rows and 6 rejected: 2 for `sku`, 3 for `qty`, 1 for `cents`. O2 and O7 are empty, O9 is all rejected, and 7 orders have items.

| SKU | Units | Cents |
| :--- | ---: | ---: |
| BAG | 3 | 7500 |
| INK | 3 | 1500 |
| PAD | 6 | 1600 |
| PEN | 6 | 900 |

4. Also load `more.ndjson`. E18 empties order O1. E07 arrives again, now readable, and counts because its earlier line was bad. Expect 11 orders (3 empty), 8 valid items and still 6 rejected. BAG is 4 units and 10000, INK 2 and 1000, PAD 6 and 1600, PEN 1 and 150: in total 13 units and 12750.

## Hints

- Check the JSON type of a value before converting it. Some conversions silently turn bad text into 0.
- Keep the list position while you expand a list, before you filter.

## Extra challenge

Accept a second message format where `qty` is called `count`, without copying your validation rules.
