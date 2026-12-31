# 11. Missing Values Lab

Build a tool that fills the gaps in a table of plant measurements and tests which way of filling is closest to the truth. It helps a made-up nursery prepare data before training a model.

**Time:** about 6–9 hours

Before you start, you should know how to read a table, calculate a mean and a median (the middle value after sorting; with an even count, the mean of the two middle ones), and split data into training and validation (checking) parts.

## What to build

- Each row has `id`, `bed`, `height` (cm, above 0) and `moisture` (percent, 0 to 100). A blank cell is missing. Zero moisture is a real value. Reject a row with text or an out-of-range number, naming its ID.
- Imputation means filling a gap with an estimate. Offer three methods: `mean`, `median`, and `bed median`.
- `bed median` uses the median of the same bed only if that bed has at least 3 known values in that column. Otherwise, including a blank or new bed, it uses the overall median.
- Learn all numbers from training rows only. Never change a known value.
- Add `height_missing` and `moisture_missing` flags: 1 if the cell was blank, else 0.
- If a training column is entirely blank, every method fills 0 and prints a warning.
- Test a method on validation rows: pretend one column is unknown, fill it, and measure MAE (mean absolute error: the average size of the miss). Skip cells that are truly blank.
- Save the learned numbers and reuse them after a restart.

## Sample data

A dash means blank.

| Training ID | Bed | Height | Moisture |
| :--- | ---: | ---: | ---: |
| T1 | A | 10 | 30 |
| T2 | A | 12 | — |
| T3 | A | — | 34 |
| T4 | A | 14 | 36 |
| T5 | A | 16 | 32 |
| T6 | B | 30 | 0 |
| T7 | B | 34 | 10 |
| T8 | B | — | — |
| T9 | B | 32 | 12 |
| T10 | B | 36 | 14 |
| T11 | C | 50 | — |
| T12 | C | — | 60 |
| T13 | C | 54 | — |
| T14 | — | 22 | 40 |

| Validation ID | Bed | Height | Moisture |
| :--- | ---: | ---: | ---: |
| V1 | A | 11 | 31 |
| V2 | A | 17 | 35 |
| V3 | B | 33 | 13 |
| V4 | B | 37 | 5 |
| V5 | C | 52 | 62 |
| V6 | D | 30 | 29 |
| V7 | A | — | 37 |

## Build and check

1. Learn from training. Height: mean 28.18, median 30, bed medians A 13, B 33, C falls back to 30. Moisture: mean 26.80, median 31, bed medians A 33, B 11, C falls back to 31.
2. Fill training with `bed median`. Expect 7 filled cells in 6 rows. T8 becomes 33 and 11, T12 height becomes 30, T2 moisture becomes 33, and T6 moisture stays 0.
3. Score validation for mean, median and bed median. Height MAE: 11.27, 10.67, 5.33. Moisture MAE: 13.66, 12.43, 7.00.
4. Save, restart, and fill `(C, —, —)`: expect 30 and 31. A row with height -5 is rejected. Add `(A, 500, 31)` to validation: the learned numbers do not change. Then blank every training moisture in a copy and fit: expect a warning, fill value 0, and all 14 moisture flags set to 1.

## Hints

- Write `fit` (learn numbers) and `transform` (apply them) as separate functions.
- Calculate flags before filling.
- Keep unrounded values and round only for display.

## Extra challenge

Fill height from the moisture of the three most similar training rows, and compare its MAE.
