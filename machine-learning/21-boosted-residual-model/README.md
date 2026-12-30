# 21. Boosted Residual Model

Build a model that improves step by step, where each small rule learns what the model still gets wrong. It helps a made-up bakery estimate trays of bread needed from a demand level.

**Time:** about 10–14 hours

Before you start, you should know averages, squared error and loops.

This method is called gradient boosting. A residual is `actual − predicted`. A stump is a rule with one question, `x ≤ threshold`, and one number for each answer.

## What to build

- Read rows of `x, y`. Reject missing or non-number values, naming the line.
- Start by predicting the mean training `y` for every row.
- Each round, try thresholds halfway between neighbouring distinct `x` values. Each side's number is its mean residual. Keep the stump whose numbers leave the smallest total squared residual; ties take the smaller threshold.
- Add `rate × stump number` to each prediction. The learning rate must be above 0 and at most 1.
- Record for each round the stump, and the training and validation MSE (mean squared error: average of squared residuals).
- Early stopping: stop after the first round whose validation MSE is not lower than the best so far. Keep only the rounds up to the best.
- Stop too if no stump would change any prediction.
- Save the starting value, rate and kept stumps. Show predictions as a chart or table.

## Sample data

Training:

| x | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| y | 2 | 2 | 2 | 2 | 10 | 10 | 14 | 14 |

Validation:

| x | 2 | 4.5 | 5 | 7 | 9 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| y | 4 | 4 | 9 | 11 | 12 |

## Build and check

1. Start at 7: training MSE 27.00, validation MSE 12.60.
2. With rate 0.5: round 1 asks `x ≤ 4.5` (numbers −5, 5), round 2 asks `x ≤ 6.5` (−1.5, 4.5), round 3 asks `x ≤ 4.5` (−1.75, 1.75). Training MSE is 8.25, 3.19, 0.89.
3. Validation MSE is 1.85, 0.16, 1.19, so training stops after round 3 and keeps two rounds. Predict `x = 6`: 8.75. Predict `x = 100`: 11.75. Explain why training error kept falling while validation error rose.
4. With rate 1: training MSE is 2.00 then 0.67, validation 3.60 then 6.53, keeping one round. Save the rate-0.5 model, restart, and get 3.75 for `x = 4.5`. Shuffled training rows give the same model. If every training `y` is 5, keep no stumps and predict 5.

## Hints

- Recalculate residuals from the current predictions every round.
- Never let validation rows choose a threshold.
- Test the stump search alone first.

## Extra challenge

Add a second input column and let each stump choose which column to ask about.
