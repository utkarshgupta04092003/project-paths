# 21. Transaction Isolation Lab

Build an expense approver that stays within budget even when several workers approve at once, and prove where simpler designs fail. It helps developers who share a database avoid costly race conditions (bugs that depend on timing).

**Time:** about 12–18 hours

Before you start, you should know transactions (changes that succeed or fail together) and be able to run PostgreSQL, a free database, with several connections.

## What to build

- Approve a pending request only if the team's approved total plus its amount is at most the limit; otherwise decline it.
- In one transaction, read, decide, add the expense if approved, and mark the request. A request is decided once and adds at most one expense.
- Run several workers at the **serializable** isolation level (the database refuses results that no one-at-a-time order could produce).
- On a serialization failure (error code `40001`) or deadlock (`40P01`), roll back and repeat the whole decision, reading again. Stop with a visible error after 20 attempts.
- Include a reset command that restores the sample.
- Write a short table of each experiment: isolation level, what each session read, who waited or failed, and the final total.

## Sample data

Files: [budgets.csv](budgets.csv), [expenses.csv](expenses.csv), [requests.csv](requests.csv). OPS has limit 120 and two approved expenses of 50. LAB has limit 200 and approved 60 and 40. Requests R01–R06 ask OPS for 20 each; R07–R22 ask LAB for 10 each.

For experiments, sessions X and Y are two terminal windows. Each wants to add an OPS expense of 20. Always run: X begins and reads, Y begins and reads, X writes, Y writes, X commits, Y commits. If any Y step has to wait, finish X, including its commit, and then continue Y.

## Build and check

1. Run one worker in request ID order. R01 and R07–R16 are approved. R02–R06 and R17–R22 are declined. OPS totals 120, LAB 200.
2. Reset. Run X and Y at `read committed`, then at `repeatable read` (each transaction sees one fixed snapshot). Both read 100, both commit, and the total is 140. This is **write skew**: each write is fine alone, but not together. Then add a `spent` column to budgets, set to 100. Instead of adding expenses, each session reads it and writes back that number plus 20. At `read committed` it ends at 120, losing one update. At `repeatable read`, Y gets `40001`.
3. Reset between runs. At `serializable`, Y fails with `40001`; its retry reads 120 and declines. Next, start each session by locking the OPS budget row (`SELECT ... FOR UPDATE`). At `read committed`, Y waits, reads 120 and declines. At `repeatable read`, Y waits but still reads 100, and the total reaches 140. Explain why in your table.
4. Reset. Run four workers on all 22 requests, ten times with a reset each time. Every run: 11 approved and 11 declined; OPS 1 and 5, total 120; LAB 10 and 6, total 200. Log the retries. Then stop one worker just before commit and kill it: its request stays pending, and a restart finishes it.

## Hints

- Pause sessions by typing each statement by hand. Timing with sleeps is unreliable.
- A retry must not reuse any number read by the failed attempt.

## Extra challenge

Keep budgets correct at `read committed` with one conditional update on `spent`, and compare waiting time with the other designs.
