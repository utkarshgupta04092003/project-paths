# 11. Missing Values Lab

Compare ways to fill missing measurements before model training.

**Time:** about 6–9 hours

Before you start, you should know medians and train/test splits.

## What to build

- Fit imputation statistics on training only.
- Retain observed values.
- Mark rows originally missing.
- Define a fallback when the training feature is entirely blank.

## Sample fixture

Training heights 2,4,blank,8. Validation heights blank,100. Alternate training has four blanks. Fallback is 0.

## Build and check

1. Fit median=4 on the observed training heights.
2. Transform training to 2,4,4,8 and flags 0,0,1,0.
3. Transform validation to 4,100 and flags 1,0. The validation extreme never changes the fitted value.
4. Fit the all-blank fixture and fill with 0, with all four flags set.

## Hints

- Implement fit and transform as separate steps.

## Extra challenge

Compare median imputation with a simple group-specific strategy.
