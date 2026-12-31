# 13. Unusual Reading Detector

Build a monitor that learns what is normal for each machine and raises an alarm when readings look strange. It helps a made-up workshop decide which machine to check, without any examples of past faults.

**Time:** about 8–12 hours

Before you start, you should know how to calculate a median (the middle value after sorting; with an even count, the mean of the two middle ones), group data by name, and save a file.

## What to build

- Read training readings per machine. Skip blanks and non-numbers, and report them. A machine needs at least 5 valid readings to be fitted.
- For each machine find the median and the MAD (median absolute deviation): the median of `|reading − median|`.
- Score a new reading as `|reading − median| / MAD`. Flag it when the score is strictly above the threshold, 3 by default.
- If MAD is 0, the score is `undefined`: never divide by zero, and never flag.
- Report `not fitted` for a machine with too few readings, `unknown machine` for a new name, and `invalid` for a bad reading.
- Raise an alarm when two scored readings in a row from the same machine are flagged. Invalid readings are ignored. After an alarm, no new one starts until that machine has an unflagged reading.
- Compare with a second method: `|reading − mean| / standard deviation`, using the population standard deviation (square root of the average squared distance from the mean).
- Save the fitted values. New readings never change them.

## Sample data

Training readings:

| Machine | Readings |
| :--- | ---: |
| Pump A | 20, 21, 19, 22, 20, 18, 21, 20, 19, 95 |
| Fan B | 50, 52, 48, 50, 54, 46, 50 |
| Saw C | 10, 10, 10, 10, 10, 12 |
| Drill D | 7, 9, blank, 8 |

Stream, in time order. A, B, C, D are the machines above.

| Time | Machine | Reading |
| :--- | ---: | ---: |
| 1 | A | 23 |
| 2 | A | 24 |
| 3 | B | 57 |
| 4 | A | 16 |
| 5 | B | 56 |
| 6 | A | 20 |
| 7 | A | 30 |
| 8 | B | 43 |
| 9 | A | 95 |
| 10 | C | 11 |
| 11 | B | blank |
| 12 | B | 40 |
| 13 | D | 8 |
| 14 | E | 5 |

## Build and check

1. Fit. A: median 20, MAD 1. B: median 50, MAD 2. C: median 10, MAD 0. D is not fitted.
2. Run the stream. Flags are at times 2, 3, 4, 7, 8, 9 and 12. Times 1 and 5 score exactly 3 and are not flagged. Time 10 is undefined, 11 invalid, 13 not fitted, 14 unknown. Alarms start at time 4 (A), 9 (A) and 12 (B).
3. Set the threshold to 5 and run again from the start: flags only at times 7 and 9, and one alarm, at time 9. Time 12 scores exactly 5.
4. For Pump A the second method has mean 27.50 and standard deviation 22.53. Even the reading 95 scores just under 3, so it flags nothing in the stream. Write two sentences on how one training spike hid later faults. Save, restart, and repeat step 2 with the same result.

## Hints

- Keep fitting and scoring in separate functions.
- Store a little state per machine for the alarm rule.

## Extra challenge

Make a slowly rising series. Compare a fixed baseline with one that refits on the last 20 readings, and say which notices the rise.
