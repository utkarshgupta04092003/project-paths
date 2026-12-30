# 12. Leakage in Patient Splits

Build a leakage audit for fictional appointment predictions.

**Time:** about 8–12 hours

Before you start, you should know classifier evaluation and feature matrices.

## What to build

- Assign each patient to one split.
- Forbid features observed after the appointment start.
- List rejected columns and crossing groups.
- Preserve fixed fixture assignments.

## Sample fixture

Visits A1,A2,B1,C1,D1. Groups A and C train, B and D test. A1 initially train and A2 mistakenly test. Fields age_at_booking, weekday, outcome_written_after_visit.

## Build and check

1. Report A as the sole crossing patient in the bad split.
2. Apply grouped assignments and see train A1,A2,C1 and test B1,D1.
3. Drop the outcome field and confirm both other columns remain.
4. Add a second late field and confirm the audit reports both rejected names before training.

## Hints

- Create a feature availability table before building a model.

## Extra challenge

Compare group and time constraints together on synthetic data.
