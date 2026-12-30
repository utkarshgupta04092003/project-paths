# 16. Service Error Budget

Build a release gate (a command that says yes or no to a release) based on how reliable a service has recently been. It helps a team decide when to stop adding features and fix problems.

**Time:** about 8–11 hours

Before you start, you should know how to read CSV files, work with dates and calculate ratios.

## What to build

- The target, or SLO (service level objective), is 99% good requests. Each line gives a day's total, errors and slow requests. Bad requests are errors plus slow.
- The window is the given date and the 6 days before it. Days without data add nothing. Dates listed as maintenance are left out completely.
- Allowed bad requests are 1% of the window total, rounded down. Remaining is allowed minus bad. Burn is the bad share divided by 1%, shown with two decimals.
- `gate <date> <feature|fix>` prints these numbers, the decision and every reason.
- A feature is held if bad is above allowed (`budget`), if that date alone has a burn of 10 or more (`fast burn`), or if the window has no data (`no data`).
- A fix always ships, and the output says it shipped as a fix.
- An override line lets a feature ship on that one date, showing its reason and what it overrode.
- An exact repeated line counts once. Two different lines for one date stop the command.
- Exit code is 0 for ship and 1 for hold.

## Sample data

| Date (2026) | Total | Errors | Slow |
| :--- | ---: | ---: | ---: |
| 04-01 | 1050 | 2 | 3 |
| 04-02 | 1000 | 1 | 3 |
| 04-03 | 2000 | 10 | 10 |
| 04-04 | 1000 | 4 | 2 |
| 04-04 | 1000 | 4 | 2 |
| 04-05 | 1000 | 3 | 2 |
| 04-06 | 500 | 400 | 0 |
| 04-07 | 1500 | 5 | 5 |
| 04-08 | 1000 | 20 | 15 |
| 04-10 | 1000 | 90 | 30 |
| 04-11 | 2000 | 4 | 2 |
| 04-12 | 3000 | 2 | 1 |
| 04-13 | 2000 | 1 | 1 |
| 04-14 | 2000 | 2 | 2 |
| 04-15 | 2000 | 0 | 0 |
| 04-16 | 2000 | 3 | 2 |
| 04-17 | 1000 | 60 | 40 |

Maintenance: `2026-04-06`. Override: `2026-04-10`, reason `partner deadline`.

## Build and check

Each check asks about a feature unless it says otherwise.

1. 04-05: total 6050, bad 40, allowed 60, remaining 20, burn 0.66, ship.
2. 04-07: total 7550, bad 50, allowed 75, remaining 25, ship. 04-08: total 7500, bad 80, allowed 75, remaining -5, burn 1.07, hold for budget. A fix on 04-08 ships.
3. 04-10: total 5500, bad 176, allowed 55; ships by override, naming budget and fast burn. 04-11 is held. 04-15: total 12000, bad 135, allowed 120, held. 04-16: total 14000, bad 140, allowed 140, remaining 0, burn 1.00, ship.
4. 04-17: remaining 20, but held for fast burn. 04-18: total 12000, bad 114, allowed 120, ship. 04-25: held for no data. Remove the maintenance date and ask about 04-07: total 8050, bad 450, allowed 80, held. Add `2026-04-16,2000,0,0`: the command fails, naming the date.

## Hints

- Add up requests first, then divide. Averaging daily percentages gives wrong answers.
- Compare whole numbers when a value sits exactly on a limit.
- A missing day and a day with zero failures are different.

## Extra challenge

Forecast how many days of clean traffic, at a chosen volume, it takes before a held service can ship.
