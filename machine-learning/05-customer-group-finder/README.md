# 05. Customer Group Finder

Build a tool that sorts customers into groups with similar habits, without being told the groups. It helps a made-up café plan different offers.

**Time:** about 11–15 hours

Before you start, you should know how to work with points, averages and loops that repeat until nothing changes.

## What to build

- Each customer has an ID, `visits` per month and `spend` per visit (in made-up coins). Reject repeated IDs, missing values and non-numbers.
- Write k-means: assign each point to its nearest centre by squared distance, move each centre to the average of its points, and repeat.
- A distance tie goes to the lower group number. A centre with no points stays where it is.
- Stop when a round's assignments match the previous round's, or after 100 rounds.
- Accept starting centres as chosen customer IDs. Run several starts and keep the result with the lowest SSE (sum of squared distances from points to their own centres).
- Reject `k` below 1 or above the number of different points.
- Save the best centres. Assign new customers to them without retraining.

## Sample data

| Training ID | Visits | Spend |
| :--- | ---: | ---: |
| C1 | 1 | 2 |
| C2 | 2 | 1 |
| C3 | 3 | 3 |
| C4 | 8 | 2 |
| C5 | 9 | 1 |
| C6 | 10 | 3 |
| C7 | 4 | 8 |
| C8 | 5 | 10 |
| C9 | 6 | 9 |

New customers, kept out of training: N1 `(3,2)`, N2 `(7,8)`, N3 `(7,3)`, N4 `(5.5,2)`.

## Build and check

1. Run `k = 1`. Expect centre (5.33, 4.33) and SSE 184.00.
2. Run `k = 3` from C1, C2, C3. The third assignment round matches the second. Groups are {C1, C3}, {C2}, and C4–C9, with centres (2, 2.5), (2, 1) and (7, 5.5). SSE is 108.00. This is a poor answer.
3. Run from C1, C4, C7. Expect {C1–C3}, {C4–C6}, {C7–C9}, centres (2,2), (9,2), (5,9), and SSE 12.00. Your best-of-starts choice must pick this result.
4. Save, restart and assign N1–N4: groups 1, 3, 2, 1. N4 is a tie between groups 1 and 2. The saved centres must not change. `k = 10` is an error.

## Hints

- Print assignments and centres after every round.
- Keep assignment and centre movement as two separate functions.
- A run that stops is not necessarily a good run.

## Extra challenge

Multiply every spend by 10, rerun, and explain how units change what "near" means. Then rescale both columns to a 0–1 range using training values only.
