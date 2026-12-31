# 14. Rare-Event Model Calibration

Build a tool that checks whether a failure warning model's percentages can be believed, repairs them, and uses them to decide when to inspect. It helps a made-up factory avoid both surprise breakdowns and wasted visits.

**Time:** about 9–13 hours

Before you start, you should know proportions, averages and predicted probabilities.

A model is well calibrated if, among cases it calls "20%", about 20% really fail.

## What to build

- Each row has a `score` from 0 to 1 and `failed` (0 or 1). Reject anything else.
- Group scores into five bins: from 0, 0.2, 0.4, 0.6 and 0.8. A boundary value goes in the higher bin; 1 goes in the last.
- Show for each non-empty bin its row count, mean score and observed failure rate.
- ECE (expected calibration error) is the sum over non-empty bins of `(rows in bin / all rows) × |failure rate − mean score|`. Bin by the probability you are judging.
- The Brier score is the average of `(probability − failed)²`. Lower is better.
- Calibrate: replace a score with the failure rate of its bin in the calibration set. If that bin was empty, keep the score and warn.
- A missed failure costs 9, a false alarm costs 1. Inspect when probability ≥ 0.1, which is `1 / (1 + 9)`.
- Save the calibration table and reload it.

## Sample data

Each line describes several identical scores. For example, the first line gives 50 calibration rows with score 0.05, of which 1 failed. Generate the rows.

| Score | Calibration rows | Calibration failures | Test rows | Test failures |
| :--- | ---: | ---: | ---: | ---: |
| 0.05 | 50 | 1 | 40 | 1 |
| 0.15 | 20 | 1 | 30 | 2 |
| 0.35 | 10 | 1 | 10 | 0 |
| 0.55 | 10 | 2 | 12 | 3 |
| 0.85 | 10 | 3 | 8 | 2 |

Learn from the calibration set only. Judge on the test set.

## Build and check

1. Show the raw test table. The first bin has 70 rows, mean score 0.093 and failure rate 0.043. The 0.6 bin is empty. ECE is 0.154 and Brier is 0.120.
2. Calibrate. The four used bins map to 0.029, 0.100, 0.200 and 0.300. On test, Brier becomes 0.068 and ECE 0.002. A baseline that always says the calibration failure rate, 0.08, has Brier 0.074. The raw model was worse than this baseline.
3. Cost the decisions on test: never inspect 72, always inspect 92, raw scores 62, calibrated probabilities 52.
4. Save and restart. Calibrating 0.2 gives 0.100, 0.8 and 1 give 0.300, and 0.7 stays 0.700 with a warning. A score of -0.1 is rejected.

## Hints

- Print the number of rows in every bin. A rate from few rows is shaky.
- ECE can look excellent while individual predictions stay vague. Read it beside Brier.
- Compare probabilities with the threshold before rounding.

## Extra challenge

Draw a reliability chart (mean score against failure rate, with a diagonal line) before and after. Then try 10 bins and explain what changes.
