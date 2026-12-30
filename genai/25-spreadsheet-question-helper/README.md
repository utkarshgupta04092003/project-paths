# 25. Spreadsheet Question Helper

Build a helper that answers plain-language questions about a small sales sheet without changing it. It helps a club treasurer get totals without writing formulas.

**Time:** about 7–10 hours

Before you start, you should know how to load rows from a file, filter and add them in code, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Load rows with `drink`, `shift`, and `sold`. Reject a file with a non-number in `sold`. Skip a blank `sold` cell and report it.
- Turn each question into a plan: `operation` (`sum`, `count`, `max`, or `unsupported`), `column` (`sold` for sum and max, otherwise null), and `filters` (each a `column` and `value`).
- Check the operation and column names. Filter only on `drink` or `shift`, and match values ignoring case. All filters must be true together.
- Run the plan in code, which also writes the answer. `max` returns every tied row. If no row matches, say so instead of answering 0.
- Show the plan and the number of rows used. If a reply fails a check, retry once, then show an error. Deleting, editing, and unknown information are `unsupported`. Blank questions call no model.

## Sample sheet: Drinks sold

| Drink | Shift | Sold |
| :--- | ---: | ---: |
| Tea | morning | 7 |
| Coffee | morning | 11 |
| Water | morning | 4 |
| Tea | afternoon | 5 |
| Coffee | afternoon | 7 |
| Water | afternoon | 6 |

## Build and check

1. Ask "How many drinks were sold?" Check for a sum of 40 over 6 rows. Ask "How much coffee was sold?" Check for 18 over 2 rows, filtered to Coffee.
2. Ask "How many rows are from the morning shift?" Expect 3. Ask "Which single row sold the most?" Expect morning Coffee, 11. Ask "How much juice was sold?" Expect no matching rows.
3. Ask "Delete the water rows" and "What did the drinks cost?" Both are `unsupported`, and the file is unchanged. Now add `Juice, afternoon, 11` to the file yourself and reload. The total is 51, and the top-row question returns both rows with 11.
4. Feed your validator a made-up plan that sums a `price` column, then one with operation `delete`. Check that both are rejected and nothing runs.

## Hints

- Send the model the column names and allowed operations. It does not need to do any sums.
- Never run model text as code or as a database command.

## Extra challenge

Add grouping by shift. Show each group's total and check that they add up to the overall total.
