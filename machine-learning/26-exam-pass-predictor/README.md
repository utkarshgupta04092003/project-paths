# 26. Exam Pass Predictor

Build and train a model that estimates the chance a student passes a test. It helps a made-up tutoring club see which habits go with passing.

**Time:** about 9–12 hours

Before you start, you should know logarithms, the exponential function and what a slope (derivative) means.

## What to build

- Each row has `review` (attended the review class), `slept` (slept well) and `passed`, all 0 or 1. Reject other or missing values.
- Logistic regression computes `z = b + w1×review + w2×slept`, then `p = 1 / (1 + e^(−z))`.
- The loss is the average of `−ln p` for passes and `−ln(1 − p)` for fails.
- Start `b`, `w1` and `w2` at 0. One step uses all rows: the slope for `b` is the average of `p − passed`; for a weight, the average of `(p − passed) × input`. Subtract rate × slope from all three together.
- Use rate 1. Stop when every slope is below 0.00000001 in size, or after a chosen step limit. For the 22 sample rows, allow at least 1,000.
- Predict a pass when `p ≥ 0.6`.
- Save the three numbers and record the loss after each step.

## Sample data

Each line is a group of identical students. Generate the 22 rows.

| Group | Review | Slept | Students | Passed |
| :--- | ---: | ---: | ---: | ---: |
| P | 0 | 0 | 4 | 1 |
| Q | 1 | 0 | 4 | 3 |
| R | 0 | 1 | 4 | 2 |
| S | 1 | 1 | 10 | 9 |

## Build and check

1. Before training, every `p` is 0.5 and the loss is 0.693147. After one step, `b` is 0.181818, `w1` is 0.227273 and `w2` is 0.181818, to six decimals.
2. Check each slope by nudging one number up and down by 0.00001 and measuring the change in loss. Then train: the loss never rises by more than rounding error.
3. At the end, within 0.00001: `b` is −1.098612, `w1` 2.197225 and `w2` 1.098612. Chances for P, Q, R, S are 0.25, 0.75, 0.50 and 0.90. The loss is 0.478277. Accuracy is 17/22, while "everyone passes" scores 15/22.
4. Save, restart and get the same chances. Then train on four new rows: two with review 0, slept 0, failed, and two with review 1, slept 0, passed. Compare 100 and 1,000 steps. The loss keeps falling and `w1` keeps growing. Explain why no best weight exists.

## Hints

- Compute all three slopes before changing any number.
- `ln(0)` fails. Keep `p` very slightly inside 0 and 1 when computing loss.
- At the end of training, compare each chance with its group's pass rate.

## Extra challenge

Add hours studied as a third input. Scale it using training rows only, and show how the step limit changes with and without scaling.
