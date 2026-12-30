# 21. Boosted Residual Model

Train a tiny additive regressor that learns what its current prediction misses.

**Time:** about 15–20 hours

Before you start, you should know squared error and shallow trees.

## What to build

- Start at the training target mean.
- Fit residuals at each step.
- Multiply additions by a fixed learning rate.
- Record predictions, residuals and mean squared error each round.

## Sample fixture

Rows x=0,1,2,3 with y=0,0,4,4. Use a regression stump with the permitted split x<2, leaf mean residuals and learning rate .5.

## Build and check

1. Initialize predictions at 2, with mean squared error 4.
2. Calculate residuals -2,-2,2,2 and first leaf means -2 and 2.
3. Update predictions to 1,1,3,3 with error 1.
4. Fit the next round: predictions .5,.5,3.5,3.5 with error .25.

## Hints

- Calculate residuals using the current ensemble each time.

## Extra challenge

Use a validation split to choose an early stopping round.
