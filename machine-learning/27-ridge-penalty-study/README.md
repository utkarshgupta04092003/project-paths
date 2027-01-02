# 27. Ridge Penalty Study

Build a tool that fits lines with a penalty for large weights, and picks the penalty honestly. It helps a made-up seed shop forecast sales from a weather score.

**Time:** about 9–12 hours

Before you start, you should know line fitting, averages and how to solve two equations with two unknowns.

## What to build

- Fit `y = b + w1×x1 + ...` with one or two inputs. Minimise the sum of squared errors plus `penalty × sum of squared weights`. This is ridge regression. Do not penalise `b`.
- Subtract each input's training average from it and `y`'s average from `y`, solve for the weights, then recover `b`.
- Reject negative penalties and rows with missing values. If the equations have no single answer, say so.
- Cross-validation: hold out one fold (fixed part of the data), fit on the others, and measure MSE (average squared error) on the held-out fold. Repeat for every fold and average.
- Try penalties 0, 5, 20 and 60. Choose the lowest average; ties take the larger penalty.
- Refit on all rows with the chosen penalty and save it.

## Sample data

Each cell is `y`.

| Fold | x = −2 | x = −1 | x = 1 | x = 2 |
| :--- | ---: | ---: | ---: | ---: |
| A | 2 | 4 | 12 | 18 |
| B | 11 | 9 | 9 | 11 |
| C | 8 | 8 | 12 | 16 |

## Build and check

Results must be within 0.000001.

1. Fit all 12 rows: `b` is 10. Slopes for penalties 0, 5, 20, 60 are 2, 1.714286, 1.2 and 0.666667. Training MSE is 8.333333, 8.537415, 9.933333 and 12.777778.
2. Cross-validate. Averages are 17.5, 15.966667, 15.416667 and 16.5625. Penalty 20 wins, although penalty 0 fits the training rows best. At penalty 20, held-out MSE for A, B, C is 33.875, 6.625 and 5.75.
3. With penalty 20, predict 13.6 at `x = 3` (penalty 0 gives 16). Now give two identical inputs, `x1 = x2 = x`. Penalty 0 has no single answer. Penalty 20 gives weights 0.75 and 0.75.
4. Multiply every `x` by 10 and fit with penalty 20. The slope is 0.198675, and the prediction at 30 is 15.960265, not 13.6. Explain why units matter. Save, restart and repeat the prediction.

## Hints

- Averages must come from the training folds only, never the held-out fold.
- Where exactly does the penalty enter the two equations?
- Print each fold's slope. How much do they disagree?

## Extra challenge

Scale each input by its training spread before fitting, convert predictions back, and repeat step 4.
