# 04. Model Scorecard

Build a tool that fits a simple fault detector and reports how good it really is. It helps a made-up repair team decide when a fan needs checking.

**Time:** about 9–13 hours

Before you start, you should know how to read a table, count results in groups, and write tests for small functions.

## What to build

- Each row has a vibration `reading` (a number) and `faulty` (0 or 1). Reject the whole file, with line numbers, if any row is invalid. Reject an empty file.
- The detector says faulty when `reading ≥ threshold`. Fit the threshold on training data only, trying every distinct training reading.
- Support two goals: highest F1, or lowest cost. Cost is `5 × missed faults + 1 × false alarms`. If thresholds tie, take the larger.
- Report the confusion matrix (counts TP: faults caught, FP: false alarms, FN: faults missed, TN: healthy passed), accuracy, precision `TP/(TP+FP)`, recall `TP/(TP+FN)`, F1 `2TP/(2TP+FP+FN)`, and cost. Print `n/a` when a bottom number is zero.
- Report a baseline that always predicts the more common training label. If equal, it predicts healthy.
- Report AUC: over every faulty–healthy pair, score 1 if the faulty reading is higher, 0.5 if equal, else 0; then average.

Show ratios to three decimals.

## Sample data

Each cell is `reading:faulty`.

Training: `2:0, 3:0, 4:0, 5:1, 6:0, 7:0, 8:1, 9:1, 10:1, 11:1`

Test: `1:0, 3:0, 4:0, 5:0, 6:1, 7:0, 8:0, 8:1, 9:1, 12:1`

## Build and check

1. Fit for F1. Expect threshold 8, with training F1 0.889. Fit for cost: expect threshold 5, with training cost 2.
2. Score the F1 detector on test. Expect TP 3, FP 1, FN 1, TN 5; accuracy 0.800, precision, recall and F1 all 0.750, cost 6.
3. Score the cost detector: TP 4, FP 3, FN 0, TN 3; accuracy 0.700, precision 0.571, recall 1.000, F1 0.727, cost 3. It is less accurate but cheaper.
4. The baseline gives accuracy 0.600, precision `n/a`, recall 0.000, F1 0.000, cost 20. Test AUC is 0.896. Add `7:2` to a copy of the test file and check that it is rejected.

## Hints

- Count the four boxes once, then compute every measure from them.
- Test your functions with all predictions healthy and all faulty.
- AUC does not depend on any threshold.

## Extra challenge

Draw precision and recall for every threshold, and explain which point you would give the repair team.
