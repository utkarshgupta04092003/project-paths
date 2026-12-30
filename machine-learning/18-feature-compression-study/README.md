# 18. Feature Compression Study

Build a tool that stores three measurements as one or two numbers and shows how much is lost. It helps a made-up pottery studio keep compact records of its jars.

**Time:** about 10–14 hours

Before you start, you should know vectors, the dot product (multiply matching entries and add) and matrix multiplication.

## What to build

- Read `height, width, weight`. Reject blanks and non-numbers.
- Use PCA (principal component analysis). Subtract each training column's mean. Build the covariance matrix: entry (i, j) is the average over training rows of `centred i × centred j`, dividing by the row count.
- Components are directions of length 1, ordered by how much the data varies along them. Find them by power iteration: multiply a starting vector by the matrix, rescale to length 1, and repeat. Then subtract `variance × component × component`, as a matrix, to find the next.
- A direction and its opposite are equivalent. Make the entry with the largest size positive; if sizes are equal within 0.000001, use the earliest column.
- Keep `k` components, from 0 to 3. A row's scores are its dot products with them. Rebuild it as `mean + sum(score × component)`.
- Error is the squared distance between original and rebuilt rows.
- Recommend the smallest `k` keeping at least 90% of total variance.
- Optional scaling: divide each centred column by its training standard deviation (square root of its variance).
- Save mean, scales and components.

## Sample data

Training rows `(height, width, weight)`:

(23,36,49), (21,40,45), (31,32,41), (29,36,37), (11,24,43), (9,28,39), (19,20,35), (17,24,31)

Validation: V1 (26,36,43), V2 (16,32,44), V3 (26,30,40).

## Build and check

1. Mean is (20,30,40). The covariance rows are (53,26,4), (26,44,22) and (4,22,29).
2. Components: (0.667, 0.667, 0.333), (0.667, −0.333, −0.667), (−0.333, 0.667, −0.667), with variances 81, 36 and 9. The kept share is 0.643 for `k = 1` and 0.929 for `k = 2`, so recommend 2.
3. Average training error for `k = 0, 1, 2, 3` is 126, 45, 9, 0. Average validation error is 51.00, 18.67, 1.33, 0.00. `k = 0` is the mean-only baseline. With `k = 2`, V3 has scores (4, 4) and rebuilds as (25.33, 31.33, 38.67).
4. Save, restart, and repeat V3. `k = 4` is an error. Multiply every weight by 100 and fit without scaling: the first component's weight entry is now above 0.99. With scaling, the kept shares are the same before and after multiplying.

## Hints

- Start power iteration at (1,1,1) and run at least 100 rounds.
- Allow a tolerance of 0.000001 when comparing.
- Fit nothing on validation rows.

## Extra challenge

Compress a small greyscale picture block by block and view the rebuilt picture for different `k`.
