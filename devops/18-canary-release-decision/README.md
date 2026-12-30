# 18. Canary Release Decision

Build a router that gives a new version a small share of users, compares it with the old one, and widens or withdraws it. A canary release like this limits how many people a bad version hurts.

**Time:** about 12–17 hours

Before you start, you should know how to run several servers, forward web requests and calculate percentages.

## What to build

- The router handles `GET /hello?user=N` and `canary <version>` starts a new copy beside the live one (the control).
- Stages send 10, then 25, then 50 percent to the canary: a user goes to it when `N` modulo 100 (the remainder) is below the percentage.
- Each stage is judged once it has exactly 100 finished requests. Stages count separately. Before that, the state is `waiting`.
- A status 500 or higher, or no reply within 3 seconds, is an error. A reply over 500 ms is slow.
- Roll back if the canary's error rate is more than 6 percentage points above control's, or its slow rate more than 10 above. Exactly 6 or 10 passes.
- Rollback sends everyone to control and stops the canary. Passing all three stages makes the canary live for everyone.
- A second `canary` during a run is refused. Save each stage's counts and decision.

## Sample versions

Listed users get an error (500) or a 1,000 ms wait; all others get a quick 200.

| Version | Users with errors | Slow users |
| :--- | ---: | ---: |
| 1 (live) | 60, 80 | 99 |
| 2 | 30, 35 | 3 |
| 3 | 2, 4, 6 | none |
| 4 | 12, 18, 22 | none |
| 5 | 11, 19, 31, 33, 44 | 5, 26, 27, 28, 29, 41 |
| 6 | none | 1, 2 |
| 7 | 11, 19, 31, 33, 44, 47 | 5, 26, 27, 28, 29, 41 |

Write a sender that calls users 0 to 99 once each, at most 10 at a time. Before each new canary run, reset the live version to 1.

## Build and check

1. Start version 2 as canary. Send users 0–98: still `waiting`. Send user 99. Canary has 0 errors and 1 slow of 10; control has 2 errors and 1 slow of 90. Stage 1 passes.
2. Send two more full rounds. Version 2 passes 25 percent (0 errors of 25) and 50 percent (2 of 50), then serves everyone.
3. Version 3 is rolled back after stage 1 (3 of 10), and user 2 then gets version 1's 200. Version 4 passes stage 1, then fails stage 2 (3 errors of 25). Version 6 fails stage 1 for slowness (2 of 10).
4. Version 5 passes all stages; at 50 percent it sits exactly on both limits: 5 errors and 6 slow of 50, against control's 2 and 1. Version 7 passes two stages and fails the third with 6 errors. During any run, a second `canary` is refused.

## Hints

- Rounding can turn "exactly on the limit" into "over it". Compare using whole numbers.
- Keep raw counts and derive rates when judging.
- Decide what happens to requests already in progress when you roll back.

## Extra challenge

Also roll back early, before 100 requests, when a stage can no longer pass.
