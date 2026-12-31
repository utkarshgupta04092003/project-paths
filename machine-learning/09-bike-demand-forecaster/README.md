# 09. Bike Demand Forecaster

Build a tool that forecasts daily bike rentals two weeks ahead. It helps a made-up hire shop plan how many bikes to prepare.

**Time:** about 20–26 hours

Before you start, you should know how to fit a straight line by least squares, group rows, and draw a simple chart.

## What to build

- Read `day,rentals`. Days start at 1, a Monday. Reject gaps, repeats, wrong order, negative counts and fewer than two complete training weeks.
- Fit a trend: for each complete week, take the mean day and mean rentals, then fit a least squares line through these points.
- Fit weekday effects: for each weekday, average `rentals − trend` over training days. Forecast `trend + weekday effect`.
- Compare with the training mean, and with seasonal naive: repeat the last training week's values.
- Score forecasts with MAE (average absolute miss). Give a range of forecast ± the largest absolute training miss, and count actual values inside it.
- Never fit on a day at or after the forecast's first day.
- Save the model and reload it. Show a chart and a table.

## Sample data

Generate days 1–70. Week number is `floor((day − 1) / 7) + 1`.

`rentals = 100 + 2 × day + weekday + swing`

Weekday values, Monday to Sunday: 10, 12, 14, 12, 20, -30, -38. Swing is +3 when week number divided by 4 leaves remainder 1 or 0, and -3 otherwise.

Days 1–56 train the model. Days 57–70 are the test set.

Day 1 is 115, day 7 is 79, day 57 is 227, and day 70 is 199.

## Build and check

1. Generate and validate the data. Fit on days 1–56: trend is `100 + 2 × day`, and the weekday effects match those above. Delete day 10 in a copy and expect an error naming the gap.
2. Forecast days 57–70. Day 57 is 224; day 70 is 202. MAE is 3.00 for your model, 18.00 for seasonal naive, and 70.00 for the training mean. All 14 values are inside your range.
3. Backtest (replay past forecasts): train on weeks 1–4 and score week 5, then train on weeks 1–8 and score week 9. Each MAE is 3.00. Changing test rentals must not change the fitted model.
4. Copy the data and subtract 40 from days 64–70, as if a new bus route opened. Without retraining, expect model MAE 23.00, seasonal naive 16.00, and 7 of 14 inside the range. Save, restart, and repeat.

## Hints

- Keep fitting, forecasting and scoring separate.
- Round only for display, and allow a tiny tolerance at range edges.
- Plot the misses in date order, not only their average.

## Extra challenge

Detect three misses in a row outside the range, then suggest retraining. Compare training on all history with only the latest four weeks.
