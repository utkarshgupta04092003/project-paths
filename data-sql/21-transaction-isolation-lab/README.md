# 21. Transaction Isolation Lab

Compare how SQL transactions behave when two writers share a budget.

**Time:** about 15–20 hours

Before you start, you should know transactions and run a local database offering snapshot and serializable isolation, such as PostgreSQL.

## What to build

- Keep two expenses initially approved within budget 120, each worth 50.
- Approve a third only when the sum permits it.
- Run the specified two-session interleaving.
- After a serialization failure retry the whole decision from fresh data.

## Sample fixture

Reset to expenses A and B. Sessions X and Y each try to insert a 20-unit expense, X1 and Y1. Begin both sessions, read both sums, attempt both inserts, commit X then attempt Y commit; a database may reject earlier.

Download the starter data from [expenses.csv](expenses.csv).

## Build and check

1. Run the approvals sequentially: X1 is saved, Y1 is declined, total 120.
2. Under snapshot isolation, verify both sessions initially read 100 and can commit writes to distinct rows, total 140.
3. Repeat with serializable transactions: one attempt is rejected with a serialization failure, and committed total is 120.
4. Retry the rejected attempt: it reads 120 and declines. It leaves no duplicate expense.

## Hints

- Always reconstruct the approval decision after restarting a transaction.

## Extra challenge

Compare a design that locks a single budget row before reading.
