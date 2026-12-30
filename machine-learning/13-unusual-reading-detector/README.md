# 13. Unusual Reading Detector

Flag unusual machine readings without needing learned labels.

**Time:** about 9–13 hours

Before you start, you should know medians and absolute deviation.

## What to build

- Fit the median and median absolute deviation on the training sample.
- Score test points by absolute deviation divided by MAD.
- Flag scores above 3.
- Use a separately named undefined score if MAD is zero.

## Sample fixture

Training values 8,9,10,11,12; test 10,13,14,2. Degenerate sample 10,10,10. Do not apply an extra Gaussian scaling factor.

## Build and check

1. Fit median 10 and MAD 1.
2. Score test values 0,3,4,8 respectively.
3. Flag only 14 and 2 under the strict threshold.
4. Fit the degenerate sample; a reading of 11 gives undefined instead of division by zero.

## Hints

- Keep the fitting window separate from values being scored.

## Extra challenge

Build a simulated drift scenario and compare expanding and frozen baselines.
