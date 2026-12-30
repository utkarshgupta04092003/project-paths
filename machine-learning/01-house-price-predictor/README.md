# 01. House Price Predictor

Build a program that learns a straight-line link between floor area and price, then estimates prices for new homes. It helps a made-up housing club give members a first guess.

**Time:** about 5–7 hours

Before you start, you should know how to read a text file, use loops and lists, and calculate an average.

## What to build

- Load training rows of `area,price` (square metres, price in thousands). Skip a row with a missing value, a non-number, or a value of zero or less, and report its line number. Stop with an error if fewer than two different areas remain.
- Fit `price = intercept + slope × area` with the least squares method, which makes the total of the squared misses as small as possible. With `dx = area − mean area` and `dy = price − mean price`: `slope = sum(dx × dy) / sum(dx × dx)` and `intercept = mean price − slope × mean area`.
- Score with MAE (mean absolute error: the average size of the miss).
- Compare with a baseline that always predicts the mean training price.
- Predict the price for a typed area. Reject invalid input. Warn when the area is outside the training range, but still predict.
- Save the slope, intercept and training range. After a restart, predict without training again.

Show results with two decimals.

## Sample data

Training file:

| Area | Price |
| :--- | ---: |
| 40 | 23 |
| 50 | 24 |
| 60 | 28 |
| 70 | 30 |
| 80 | 35 |

Test file. Never use it for fitting:

| Area | Price |
| :--- | ---: |
| 45 | 25 |
| 55 | 26 |
| 65 | 29 |
| 75 | 34 |

## Build and check

1. Load and fit the training file. Expect slope 0.30 and intercept 10.00. Add the line `60,cheap` and check that it is reported and the model does not change.
2. Score both files. Training MAE is 0.80 and baseline training MAE is 3.60. Test MAE is 1.00 and baseline test MAE is 3.00 (the baseline predicts 28.00).
3. Save, restart, and ask for area 45: expect 23.50. Ask for area 100: expect 40.00 with a range warning. Ask for area -5: expect an error.
4. Add one mistyped home, `90,79`, to a copy of the training file and fit again. Expect slope 0.90, intercept -22.00, and test MAE 6.75. Write one sentence on why one row did so much damage.

## Hints

- Calculate both means before anything else.
- Keep fitting and predicting in separate functions, so predicting cannot see the training rows.
- Plot the points and the line if you can. The bad row is easy to see.

## Extra challenge

Fit the line by gradient descent (many small steps that reduce the error) and compare its slope and intercept with your exact answer.
