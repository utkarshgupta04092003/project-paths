# 29. Delivery Time Range Predictor

Build a tool that gives a delivery time as a range, not one number, and checks how often the range is right. It helps a made-up noodle shop make promises it can keep.

**Time:** about 8–11 hours

Before you start, you should know medians, sorting and percentages.

## What to build

- Rows hold a zone and a whole number of minutes. Reject blank or negative values, naming the line.
- The point prediction is the training median (middle value; average the two middle ones) of the zone. An unknown zone uses the median of all training rows.
- Calibration rows are separate data for sizing ranges. Their error is `|actual − prediction|`.
- For coverage `P` percent and `n` errors, take the `k`th smallest error, where `k = (n + 1) × P / 100`, rounded up. Call it the radius. If `k > n`, report `no finite range`. Use whole-number arithmetic. This method is called split conformal prediction.
- The range is prediction − radius to prediction + radius, ends included.
- Offer a pooled radius (all zones) and a zone radius. A zone without calibration rows uses the pooled one.
- Report test coverage (share inside the range) for each zone and in total, and the average width.

## Sample data

Each list holds minutes.

| Set | near | far |
| :--- | ---: | ---: |
| Training | 18, 20, 22, 19, 25 | 35, 40, 45, 38, 50 |
| Calibration | 21, 19, 22, 17, 20, 24, 23, 15, 28 | 42, 37, 46, 33, 50, 40, 52, 29, 58 |
| Test | 20, 26, 15, 18, 25 | 52, 28, 29, 53, 40 |

## Build and check

1. Predictions are near 20 and far 40. An unknown zone `hill` gets 30.
2. At 80%, the pooled radius is 11, and the zone radii are near 5 and far 12. At 90%, they are 18, 8 and 18. At 95%, all three are `no finite range`.
3. At 80% pooled, coverage is near 5/5, far 2/5, total 7/10, average width 22. With zone radii it is near 4/5, far 4/5, total 8/10, average width 17. Explain what the pooled total hides.
4. Save, restart and predict at 80% with zone radii: near is 15–25, far 28–52 and `hill` 19–41. Changing a test time must not change any range. A blank time is rejected.

## Hints

- Training picks the centre. Calibration only picks the width.
- Check rows that fall exactly on a range end.
- Coverage on ten rows is very uncertain. Say so in the report.

## Extra challenge

Generate 1,000 new datasets with one fixed rule and seed, and plot how coverage varies when calibration has 9, 49 or 199 rows.
