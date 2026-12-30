# 25. Spreadsheet Question Helper

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Turn simple requests into read-only operations on sample sheets and verify the totals.

## Sample setup

Use a table with Tea 12, Coffee 18, and Water 10 under Drinks sold.

## Build and check

1. Ask for total drinks. Run a checked read-only sum and answer 40.
2. Ask for Coffee only. Show the filters used and confirm the answer is 18.
3. Ask to delete a row or use an unknown column. Refuse the unsupported operation and leave the table intact.

## Hints

- Limit model choices to known columns and a small list of operations.

## Extra challenge

Add grouping by shift and show how the group totals add up.
