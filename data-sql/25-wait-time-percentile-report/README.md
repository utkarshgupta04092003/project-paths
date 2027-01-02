# 25. Wait-Time Percentile Report

Build a report on how long people wait at a clinic's desks. It helps a manager see the long waits that an average hides.

**Time:** about 6–9 hours

Before you start, you should know grouped queries, sorting, and how to subtract two times.

## What to build

- Load desks and visits (all on one day). A wait is `called` minus `arrived`, in whole minutes.
- An identical repeated row counts once. Reject an unknown desk or a call before arrival.
- A blank `called` means the person left. Count them as `left`, never as a wait.
- The **percentile** P is the wait that P percent of people did not exceed. Use **nearest rank**: sort the n waits and take number `ceil(P × n / 100)`, counting from 1. `ceil` means round up.
- For each desk, show served, left, mean, P50 (the median), P90 and the number of waits over 20 minutes. Exactly 20 is not over.
- Show the same for each desk and shift. An arrival before 12:00 is `morning`, otherwise `afternoon`.
- A group with no waits still appears, with `none` for mean and percentiles.
- The all-desks line uses all waits together, not an average of desk results.
- Show means and percentiles with one decimal, halves up.

## Sample data

Files: [desks.csv](desks.csv), [visits.csv](visits.csv).

## Build and check

1. Load. Of 20 rows, 1 is a repeat and 2 are rejected (V16, V18). Expect 14 served and 3 left.
2. Report by desk:

| Desk | Served | Left | Mean | P50 | P90 | Over 20 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Intake | 10 | 1 | 7.7 | 5.0 | 20.0 | 1 |
| Pharmacy | 4 | 1 | 18.3 | 15.0 | 30.0 | 2 |
| Lab | 0 | 1 | none | none | none | 0 |
| Records | 0 | 0 | none | none | none | 0 |
| All | 14 | 3 | 10.7 | 5.0 | 25.0 | 3 |

3. Report by desk and shift, 8 rows. Intake morning: 5 served, P50 4, P90 12. Intake afternoon: 5 served, P50 5, P90 21. Pharmacy morning: 3 served, P50 15, P90 30. Pharmacy afternoon: 1 served, P50 25, P90 25. The other 4 rows show `none`.
4. Add a second method, **interpolation**: position `1 + P × (n − 1) / 100`; if it falls between two waits, move that fraction of the way from the lower to the higher. P50 and P90 become: Intake 5.0 and 20.1; Pharmacy 20.0 and 28.5; all desks 6.0 and 23.8. Write two sentences on which method you would report and why.

## Hints

- Start from the desk and shift combinations, then attach the waits.
- Decimal arithmetic can make `ceil` jump one place too far. `(P × n + 99) / 100` with integer division avoids it.
- Check how your language rounds 18.25.

## Extra challenge

Your database may have built-in percentile functions. Find which of your two methods each one matches, and prove it with these rows.
