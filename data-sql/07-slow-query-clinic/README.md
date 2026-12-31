# 07. Slow Query Clinic

Make a large practice database, find why four queries do too much work, and fix them. It helps you keep a growing shop app fast.

**Time:** about 14–20 hours

Before you start, you should know joins and grouped queries, what an index (a sorted lookup structure) is, and how to show your database's query plan (its chosen steps).

## What to build

- A repeatable script that creates and fills `customers` and `orders` using the rule below, with primary keys but no other indexes.
- The four queries, first written as described, then improved.
- For each query, save the result, plan, rows read, and time, before and after. Rows read means table rows or index entries examined. If your database cannot report it, record whether the plan scans everything or searches an index.
- Improvements must not change any result.
- Time each query 20 times and report the middle two values' average. Time is evidence, not the pass rule.

## Data rule

Customers have `id` 1 to 10,000, `email` as `user{id}@example.com`, and `city` chosen by `id mod 5` (remainder after dividing by 5): 0 Arbor, 1 Bayfield, 2 Cedar, 3 Dunmore, 4 Elkton.

Orders have `id = n` from 1 to 200,000:

- `customer_id = ((n * 7) mod 10000) + 1`
- `order_date = 2030-01-01 + (n mod 365) days`
- `status`: `open` if `n mod 100` is 0; `cancelled` if it is 1 to 4; otherwise `done`
- `total_cents = 100 + (n mod 900)`

## The four queries

- Q1: count and total cents of orders for customer 4322.
- Q2: count open orders in March 2030. Start by extracting the month and year from each date.
- Q3: count open orders per city, listing all five. Start by joining everything and filtering in your own code.
- Q4: find the ID and city where the lowercased email is `user777@example.com`.

## Build and check

1. Generate the data. Expect 2,000 open, 8,000 cancelled, and 190,000 done orders, with total cents 109,830,200.
2. Record the starting queries. Q1 gives 20 orders and 10,160 cents. Q2 gives 164. Q3 gives Bayfield 2,000 and every other city 0. Q4 gives 777, Cedar.
3. Improve them. Results stay identical. Q1 reads at most 100 rows, Q2 at most 2,000, and Q4 at most 10. For Q3, explain your plan and compare rows returned to your code before and after.
4. Add orders 200,001 to 210,000 by the same rule. Now Q1 gives 21 and 10,863, Q2 gives 172, and Bayfield has 2,100. Recheck plans and compare the time to insert these rows with and without your indexes, starting from the same 200,000.

## Hints

- A function wrapped around a column may stop an ordinary index from helping.
- Column order matters in an index with several columns.
- Refresh database statistics (its notes about your data) if a plan looks strange.

## Extra challenge

Find a query where your database ignores an index on purpose, and explain why.
