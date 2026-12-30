# 14. Rare-Event Model Calibration

Compare probability estimates against observed events for a fictional equipment warning model.

**Time:** about 10–14 hours

Before you start, you should know proportions and predicted probabilities.

## What to build

- Use fixed bins [0,0.5) and [0.5,1].
- Ignore empty bins in the calibration error.
- Calculate the weighted absolute gap and a decision cost with false negatives worth three false positives.

## Sample fixture

Scores and outcomes: (.1,0),(.2,1),(.2,0),(.3,0),(.6,1),(.8,0). Flag estimates greater than or equal to the threshold.

## Build and check

1. Compute low-bin predicted average .20 and observed rate .25.
2. Compute high-bin predicted average .70 and observed rate .50.
3. Compute weighted absolute calibration error .10 across the sample.
4. At threshold .5 see one false negative and one false positive, cost 4; at .2 see zero false negatives and three false positives, cost 3.

## Hints

- Compute calibration and threshold performance independently.

## Extra challenge

Compare calibration error before and after fitting a calibrator on a separate validation split.
