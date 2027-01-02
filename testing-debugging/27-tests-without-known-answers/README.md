# 27. Tests Without Known Answers

Test a shop search without writing down the expected results. Instead, change the input and check how the output should change. This is called metamorphic testing, and it helps when correct answers are costly to work out.

**Time:** about 7–10 hours

Before you start, you should know lists, sorting, functions and unit tests.

## What to build

- The correct search returns the IDs of all items whose name contains every query word, ignoring capitals, with price at most `max`. It sorts by price, then ID. A query has at least one word.
- Each relation (a rule linking two runs) builds a follow-up from a source case, runs both and compares.
- R1: reverse the item list; same result. R2: write the query in capitals; same result. R3: add 100 to every price and to `max`; same result.
- R4: for queries with two or more words, drop the last word; every source result stays.
- R5: raise `max` by 50; every source result stays.
- Report each broken relation with both inputs and outputs.

## Sample data and code

| ID and name | Price |
| :--- | ---: |
| 1 Red Mug | 8 |
| 2 Blue Mug | 8 |
| 3 Red Pen | 2 |
| 4 Green Pen | 12 |
| 5 Lamp | 30 |
| 6 Red Lamp | 25 |
| 7 Notebook | 5 |
| 8 Blue Notebook | 10 |
| 9 Mug Rack | 15 |
| 10 Penknife | 9 |
| 11 Desk | 80 |
| 12 Red Chair | 45 |

```text
search(items, query, max):
    hits = []
    for item in items:
        if item.price <= max and ANY word of split(query) is inside lower(item.name):
            add item to hits
    stable sort hits by price written as text
    return IDs of the first 5 hits
```

A stable sort keeps tied items in their old order. Source cases (query, max): S1 (`mug`, 20), S2 (`pen`, 20), S3 (`red`, 50), S4 (`red mug`, 50), S5 (`e`, 20).

## Build and check

1. Type the code and run all relations on all cases. Broken: R1 for S1, S4, S5; R2 for all five; R3 for all five; R4 for S4; R5 for S5. That is 15.
2. Lowercase the query words. Only R2 becomes clean.
3. Sort by price as a number, then ID: R1, R3 and R5 become clean. Require every word: R4 becomes clean.
4. R1 to R5 now pass, but a fault remains. Add R6: at `max` 20, every result for `pen` must also appear for `e`, since `pen` contains `e`. It fails on item 4. Remove the limit of five. All relations pass, and S5 returns `3, 7, 1, 2, 10, 8, 4`.

## Hints

- A relation must be true for every correct program. Check that first.
- Text order puts `12` before `2`.

## Extra challenge

Generate 100 random source cases from a fixed seed (a number that repeats the same choices) and report the shortest failing query.

## Check your findings

| Fault | Found by |
| :--- | ---: |
| Query keeps capitals | R2 |
| Ties follow input order | R1 |
| Prices sorted as text | R3 |
| Any word is enough | R4 |
| Only five results | R6 |

Passing relations do not prove the search correct: one that always returns nothing passes all six. Keep one known example too.
