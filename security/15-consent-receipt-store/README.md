# 15. Consent Receipt Store

Build the part of a newsletter app that remembers what each person agreed to. It helps the app use data only for allowed purposes and show proof later.

**Time:** about 9–13 hours

Before you start, you should know timestamps, persistent storage and automated tests.

Use only the made-up people below, on your own computer.

## What to build

- Consent (permission to use data) is separate for `updates`, `analytics` and `partners`.
- Each purpose has a notice version such as `1.1`. A new first number is a major change and needs fresh consent. A new second number is minor, so consent continues.
- A grant must name the current version, or it is rejected. A revoke (withdrawal) is always accepted. Revoking `all` writes three receipts, one per purpose.
- Every accepted decision creates a receipt: a permanent record with its request ID, person, purpose, decision, version (grants only) and time. Receipts are never edited or deleted.
- The latest decision wins. At equal times, the later line wins.
- Repeating a request ID returns its earlier receipt and changes nothing.
- `recipients(purpose, time)` returns allowed people in name order, using only events up to and including that time.
- Data survives restart. A test clock supplies times.

## Sample events

All three purposes start at version `1.0` at time 0. The line number is the request ID.

```text
 1  t10  ana grant updates 1.0
 2  t10  ana grant analytics 1.0
 3  t20  ben grant updates 1.0
 4  t20  ben grant partners 1.0
 5  t30  cai grant analytics 1.0
 6  t30  cai revoke analytics
 7  t40  ana revoke updates
 8  t40  dee revoke partners
 9  t50  publish updates 1.1
10  t60  cai grant updates 1.0
11  t60  cai grant updates 1.1
12  t70  publish analytics 2.0
13  t80  ben grant analytics 2.0
14  t90  ana grant updates 1.1
15  t100 ben revoke all
16  t110 dee grant analytics 2.0
17  t110 eve grant partners 1.0
```

## Build and check

1. Replay lines 1–8. There are 8 receipts. Recipients are: updates ben; analytics ana; partners ben. cai and dee are allowed nothing.
2. Replay 9–11. Line 10 is rejected as out of date. There are 9 receipts. Updates recipients are ben and cai.
3. Replay 12–14. There are 11 receipts. Updates: ana, ben, cai. Analytics: only ben, because ana agreed to version 1.0. Partners: ben.
4. Replay 15–17. There are 16 receipts. Updates: ana, cai. Analytics: dee. Partners: eve. Send line 3 again: still 16, and ben stays withdrawn. Restart, then check history: ana is an analytics recipient at time 69 but not 70; ben gets updates at 99 but not 100.

## Hints

- Calculate who is allowed from the history. A separately edited yes/no value can drift away from it.
- A published version is an event too.

## Extra challenge

Build a small page where a signed-in test user sees their receipts and withdraws a purpose.
