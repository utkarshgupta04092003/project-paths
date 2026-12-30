# 10. Data Quality Monitor

Build a monitor that tests each daily batch of weather readings, blocks bad batches, and tracks problems until they clear. It helps an analyst learn about broken data before it reaches reports.

**Time:** about 28–40 hours

Before you start, you should know SQL grouping, transactions (changes that all happen or none do), reading a settings file, and building a simple report page.

## What to build

- Keep the rules in a settings file. Refuse unknown rule types. A rule that crashes is `errored` and blocks the batch.
- Save every rule's result, failing row numbers or station IDs, and the rule version.
- A batch is `blocked` if any error rule fails. Otherwise it is `passed`, and all its rows join the trusted table together. Warnings do not block.
- One alert per failing rule opens on first failure, counts failing batches in a row, and resolves when the rule passes. A later failure opens a new alert. Skipped rules change nothing.
- Score is passed rules divided by rules not skipped, as a percentage to one decimal.
- Re-running the latest batch first undoes its alert changes and trusted rows, then evaluates it again. Nothing is counted twice.
- Show a page with batch history, scores, failures, and open alerts.

| Rule | Level | Passes when |
| :--- | ---: | :--- |
| R1 complete | error | every `temp` is present |
| R2 unique | error | no `id` repeats in the batch or trusted rows; all copies fail |
| R3 station | error | station is ST1, ST2, or ST3 |
| R4 range | error | present `temp` is -40 to 60 inclusive |
| R5 status | warning | status is `ok` or `check` |
| R6 volume | error | rows are from half to twice the last passed batch; skip if none |
| R7 fresh | warning | every row date equals the batch date |
| R8 coverage | warning | all three stations appear |

## Sample batches

Each row is `id,station,temp,status`. The row date equals its batch date, in August 2030, except where noted.

```text
Aug 1: 1,ST1,20,ok  2,ST1,21,ok  3,ST2,18,ok  4,ST2,19,ok  5,ST3,-40,ok  6,ST3,60,check
Aug 2: 7,ST1,,ok  8,ST1,22,ok  9,ST2,61,ok  10,ST2,19,bad  11,ST9,17,ok  11,ST3,16,ok
Aug 3: 12,ST1,23,ok  13,ST1,24,warm
Aug 4: 14,ST1,20,ok  15,ST2,21,ok  16,ST3,22,ok (row dated Aug 3)
Aug 5: 17,ST1,20,ok  18,ST1,21,ok  19,ST2,18,ok  20,ST2,19,ok  21,ST3,22,ok  22,ST3,23,ok  23,ST1,24,ok
```

## Build and check

1. Run August 1 and 2. Scores are 100.0 (R6 skipped) and 37.5. August 2 fails R1 to R5 and is blocked, opening 5 alerts.
2. Run August 3. R5, R6, and R8 fail; score 62.5. R1 to R4 resolve, R5 has count 2, and it is blocked.
3. Run August 4 and 5. August 4 passes with only R7 failing, score 87.5. August 5 is blocked by R6, also 87.5. In total 9 alerts exist, only the new R6 alert is open, and there are 9 trusted rows.
4. Re-run August 5: nothing changes. Change R6's upper limit to three times and re-run. It passes with 100.0, leaving 16 trusted rows, 8 alerts, none open.

## Hints

- Separate measuring a rule from deciding what happens next.
- Record what each batch changed so it can be undone.

## Extra challenge

Add a rule that flags a station whose average temperature jumps sharply from its last passed batch.
