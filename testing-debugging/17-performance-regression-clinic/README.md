# 17. Performance Regression Clinic

Speed up a slow sales report without changing its answers, and add a test that fails if it becomes slow again. You measure work by counting steps, which is steadier than a stopwatch.

**Time:** about 9–13 hours

Before you start, you should know maps (lookup tables that find a value by its key), sorting and timing a piece of code.

## What to build

- A report from customers (ID, name) and orders (order ID, customer ID, cents).
- One row for each customer with an order: ID, name, order count and total. Order by total, largest first, then ID, smallest first.
- List orders with an unknown customer under `unmatched`, in input order. If a customer ID appears twice, the first row wins.
- A slow version: for each order, read customer rows from the start and stop at the first match. Count each row read.
- A fast version: build one map from the customers, then look up each order. Count one for each customer row read while building, and one for each lookup.
- A budget test that fails if the fast version's count exceeds customers plus orders.

## Sample data

```text
customers: 1 Ada, 2 Bo, 3 Cy, 4 Dee, 2 Bea, 5 Eve
orders:    O1 3 500, O2 1 200, O3 2 700, O4 9 100, O5 3 200,
           O6 1 500, O7 5 0,   O8 2 0,   O9 8 300, O10 4 100
```

Large data: customers 1 to 200, named `N` plus the ID. Order `j`, for `j` from 1 to 1000, has customer `((j − 1) mod 250) + 1` and 100 cents (`mod` is the remainder).

## A teammate's "fast" version

Maps list keys in the order first added. Sorting keeps that order for equal values.

```text
totals = empty map
for o in orders:
    index = empty map
    for c in customers: index[c.id] = c; count = count + 1
    count = count + 1
    if o.customer not in index: continue
    if o.customer not in totals: totals[o.customer] = (0, 0)
    add 1 and o.cents to totals[o.customer]
for each id in totals: make row (id, index[id].name, totals[id])
sort rows by total, largest first
```

## Build and check

1. Write the slow version. Rows: Ada, Bo, Cy (each 2 orders, 700), Dee (100), Eve (0). Unmatched: O4, O9. Count: 34.
2. Write the fast version. Same report, count 16. The teammate's count is 70.
3. On the large data, both give 200 rows of 400 cents, in ID order, and 200 unmatched orders. Counts: slow 120400, fast 1200.
4. Double it: 400 customers, 2000 orders, `mod 500`. Slow counts 480800, fast 2400. Time both, seven runs each, and report the median (middle value) with the sizes. Use a profiler (a tool that shows where time goes) on the slow one and note the busiest part.

## Hints

- Compare the two reports automatically before you compare speed.
- Print the count after the first order. Is it what you expected?

## Extra challenge

Add a product list and a second lookup. Set a new budget and justify it.

## Check your findings

| In the teammate's version | Right | Wrong |
| :--- | ---: | ---: |
| Name of customer 2 | Bo | Bea |
| Unmatched orders | O4, O9 | not listed |
| Tied rows | 1, 2, 3 | 3, 1, 2 |
| Count on small data | 16 | 70 |

The causes: later duplicates overwrite earlier ones, unknown customers are skipped, ties have no ID rule and the map is rebuilt for every order.
