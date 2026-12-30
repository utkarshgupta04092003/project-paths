# 20. Experiment Assignment Report

Measure purchase rates in a fictional signup experiment.

**Time:** about 12–17 hours

Before you start, you should know distinct counts and percentages.

## What to build

- Use the earliest event order assigning each user.
- Flag users exposed to both variants and exclude them from reported rates.
- Count a user once even with repeat purchases.
- Ignore purchases before assignment.

## Sample fixture

Ordered rows (position,user,event): 1,A,buy; 2,A,control; 3,B,control; 4,C,trial; 5,C,buy; 6,C,buy; 7,D,trial; 8,D,control; 9,E,trial; 10,B,buy.

Download the starter data from [events.csv](events.csv).

## Build and check

1. Flag only D for conflicting assignment.
2. Count eligible assignments: control 2 and trial 2.
3. Count eligible converters: B and C. The rates are both 50%.
4. Move B's purchase before B's assignment, then check control is 0% and trial stays at 50%.

## Hints

- Deduplicate at user level before aggregating rates.

## Extra challenge

Compute a confidence interval on a larger synthetic experiment.
