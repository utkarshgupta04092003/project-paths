# 15. Subgroup Fairness Audit

Check error rates across fictional equipment categories before comparing two decision systems.

**Time:** about 11–16 hours

Before you start, you should know confusion matrices and reporting.

## What to build

- Compute false positive and true positive rates per group.
- Report sample denominators.
- Mark rates with zero denominators as undefined.
- Make overall totals from counts.

## Sample fixture

Groups and outcomes summarized as TP,FP,TN,FN: A 3,1,3,1; B 1,2,2,3; C 0,0,0,1.

## Build and check

1. Compute A TPR 75% and FPR 25%.
2. Compute B TPR 25% and FPR 50%, then report A–B TPR gap 50 percentage points.
3. Show C TPR 0% and FPR undefined.
4. Combine counts: overall TPR 4/9 and FPR 3/8.

## Hints

- Group counts before calculating rates and keep sample sizes visible.

## Extra challenge

Add uncertainty ranges for subgroup rates using resampling.
