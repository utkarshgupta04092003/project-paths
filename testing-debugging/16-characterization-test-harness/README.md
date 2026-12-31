# 16. Characterization Test Harness

Build a safety net before someone cleans up an old ferry fare rule. Characterization tests record what code does now, right or wrong, so nobody changes prices by accident.

**Time:** about 10–14 hours

Before you start, you should know functions, nested loops, file handling and parameterized tests (one test run with many inputs).

## What to build

- A recorder that runs the old function on every input combination and saves one row per case.
- Ages 0, 11, 12, 13, 65, 66; days `Mon`, `Tue`; member no, yes; group sizes 1, 4, 5, 10. That is 96 cases, always in the same order.
- A comparer that runs a new function on the saved cases and lists each different row with both fares.
- An approval file for intended changes: input, old fare, new fare and reason.
- The check fails on a difference with no approval, and on an approval that no longer matches a real difference.
- Re-recording needs an explicit command. A normal check never writes the saved rows.
- A note of odd old behaviour, such as code that can never run.

## Sample code

Fares are per person, in cents. `//` divides and rounds down. The old code is the truth, even where it looks strange.

```text
oldFare(age, day, group, member):
    p = 1000
    if age <= 12: p = 500
    if age > 65: p = 700
    if day == "Tue": p = p - 200
    if member: p = p * 90 // 100
    if group >= 5: p = p - 100
    else if group >= 10: p = p - 250
    if p < 400: p = 400
    return p

newFare(age, day, group, member):      // a teammate's rewrite
    if age < 12: p = 500
    else if age >= 65: p = 700
    else: p = 1000
    if member: p = p * 90 // 100
    if day == "Tue": p = p - 200
    if group >= 10: p = p - 250
    else if group >= 5: p = p - 100
    return larger of p and 400
```

## Build and check

1. Record the old function. There are 96 rows, their fares add up to 54280 and 40 of them are 400.
2. Compare the rewrite. Exactly 43 rows differ.
3. Copy the old function four times and put one of the rewrite's changes in each copy. Different rows: age 12 change, 16; age 65 change, 16; member-before-Tuesday change, 10; group of 10 change, 10.
4. Correct the rewrite until 0 rows differ. The owner then asks for one change only: groups of 10 or more get 250 off. Add it: 10 rows differ. Approve them one by one in the file and the check passes. Undo the change and the check reports 10 unused approvals.

## Hints

- Do not decide what the fare should be while recording. Only record.
- Keep tidying the code and changing prices as separate steps.

## Extra challenge

Record which `if` branches the 96 cases reach, and name any branch that no input can reach.

## Check your findings

| Input (age, day, group, member) | Old fare | Rewrite |
| :--- | ---: | ---: |
| 12, Mon, 1, no | 500 | 1000 |
| 65, Mon, 1, no | 1000 | 700 |
| 13, Tue, 1, yes | 720 | 700 |
| 13, Mon, 10, no | 900 | 750 |

These four rows are the four changes. The old group of 10 branch never runs, because a group of 10 is already caught by `group >= 5`.
