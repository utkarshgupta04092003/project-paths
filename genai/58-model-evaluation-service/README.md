# 58. Model Evaluation Service

Build a service that runs the same questions against different model setups and compares the results case by case. It helps a team notice when a change breaks answers that used to work.

**Time:** about 12–18 hours

Before you start, you should know how to call a language model from a background job, store run results, and compare records by ID. Any local or hosted models are fine.

## What to build

- Save configurations (model, instruction, settings). A run keeps a frozen copy, so later edits do not change it.
- Ask for `floor` (1, 2, 3, or null) and `colour` (red, blue, green, yellow, white, or null). A case passes only when both match. A badly formed or disallowed reply fails.
- Schedule a run for a time. Use a clock your tests can set. A due run starts once, even after a restart.
- A call error is `error`, not a fail. A run with errors is `incomplete`; show passes out of finished cases. Retry only the errors.
- Compare two complete runs by question ID: newly failing, fixed, still failing, and unchanged passes.
- Report passes overall and by category.

## Sample test set

For `n` from 1 to 29, locker `n` is on floor `1 + ((n - 1) mod 3)`. Its colour is item `(n - 1) mod 5` of red, blue, green, yellow, white, counting from 0. Put these facts in the instruction.

Question `n` is "Where is locker `n`, and what colour is it?" Question 30 asks about locker 99, which is not listed, so both fields must be null. Categories are A (1–10), B (11–20), and C (21–30).

Create three configurations, X, Y, and Z. For testing, a fake model replays correct replies except these failures: X fails 3, 12, 30. Y fails 12. Z fails 3, 4, 21, 22, 23, 30.

## Build and check

1. Run all three. Expect X 27/30, Y 29/30, and Z 24/30. By category A, B, C: X is 9, 9, 9; Y is 10, 9, 10; Z is 8, 10, 6.
2. Schedule X again for one hour later. Before then, nothing runs. Advance the clock and restart the service. Expect exactly one new run. Make this replay fail only 12, 17, and 30. Against the first X run: 17 newly fails, 3 is fixed, 12 and 30 still fail, though both totals are 27.
3. Run X with its first replay, but make questions 5, 6, and 7 raise errors once. Expect `incomplete`, 24/27. Retry. Expect `complete`, 27/30, and 33 call attempts in total.
4. Replay `floor: 4` for question 1 and check that it fails. Then run one real model and inspect three replies by hand.

## Hints

- Give each result a unique pair: run ID and question ID.
- Keep raw replies, so you can improve a scoring rule and see what changes.

## Extra challenge

Run each question three times and flag those whose result varies.
