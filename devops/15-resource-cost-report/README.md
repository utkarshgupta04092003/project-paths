# 15. Resource Cost Report

Explain a fictional environment's monthly costs without cloud credentials.

**Time:** about 9–13 hours

Before you start, you should know CSV and arithmetic.

## What to build

- Convert usage into cents with a fixed rate per type.
- Roll up by owner.
- Track missing owners as unassigned.
- Compare against a per-owner budget and expose exact inputs.

## Sample fixture

Usage (type,units,owner): CPU,10,web; disk,20,web; CPU,15,data; disk,5,data; disk,6,blank. Rates CPU=4 and disk=2 cents. Budgets web=75, data=70 cents.

## Build and check

1. Compute per-row costs 40,40,60,10,12.
2. Group to web 80, data 70 and unassigned 12.
3. Flag only web for budget overage of 5 cents.
4. Increase disk price to 3: report web 100, data 75 and unassigned 18.

## Hints

- Keep rate tables separate and treat missing rates as errors.

## Extra challenge

Allocate an explicitly shared resource using measured usage ratios.
