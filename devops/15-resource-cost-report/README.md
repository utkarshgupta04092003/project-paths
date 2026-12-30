# 15. Resource Cost Report

Build a command that turns a month of server usage records into a bill for each team. It helps teams see what they spend and why, using made-up data and no cloud account.

**Time:** about 8–12 hours

Before you start, you should know how to read CSV files, group and sort records, and calculate with whole numbers.

## What to build

- `report --month 2026-03` counts records dated in that month and skips others. All money is in whole cents.
- A record costs units times the rate for its resource: the rate with the latest `from` date on or before the record's day.
- Reject, list with a reason, and do not count: an unknown resource, no rate on that day, or units that are not a whole number of 0 or more.
- An exact repeated record counts once. One ID with different contents stops the whole report.
- A blank owner is `unassigned`. Owner `shared` is pooled for the month and split between teams in proportion to their counted `cpu` units. `unassigned` gets no share. Give each team its share rounded down, then hand out leftover cents one each, largest lost fraction first, ties by team name. If no team used cpu, show `shared` as its own row.
- Show every team that has usage or a budget, highest spend first, ties by name. Status is `OVER` with the amount only if spend is above budget, otherwise `OK`; `-` if no budget.
- `explain <team>` lists the lines that make up its total.

## Sample data

`rates.csv`:

| resource | from | cents |
| :--- | ---: | ---: |
| cpu | 2026-01-01 | 4 |
| cpu | 2026-03-16 | 5 |
| disk | 2026-01-01 | 2 |
| net | 2026-03-10 | 1 |

`usage.csv`:

```text
id,day,owner,resource,units
u01,2026-03-01,web,cpu,100
u02,2026-03-15,web,cpu,50
u03,2026-03-16,web,cpu,50
u04,2026-03-05,web,disk,40
u05,2026-03-02,data,cpu,200
u06,2026-03-20,data,cpu,60
u07,2026-03-08,data,disk,300
u08,2026-03-12,data,net,90
u09,2026-03-18,ml,cpu,140
u10,2026-03-04,ml,disk,25
u11,2026-03-09,ml,net,500
u12,2026-03-10,ml,net,30
u13,2026-03-03,,cpu,25
u14,2026-03-22,,disk,7
u15,2026-03-06,shared,disk,450
u16,2026-03-25,shared,net,101
u02,2026-03-15,web,cpu,50
u17,2026-03-11,web,gpu,5
u18,2026-03-13,data,cpu,-4
u19,2026-02-28,web,cpu,999
u20,2026-03-31,web,net,0
```

Budgets: web 1264, data 2000, ml 1000, ops 500.

## Build and check

1. Without splitting yet: 16 records counted; `u11`, `u17`, `u18` rejected. Direct costs are web 930, data 1790, ml 780, unassigned 114, shared 1001, total 4615.
2. Split shared: web gets 334, data 434, ml 233.
3. The report shows data 2224 `OVER` 224; web 1264 `OK`; ml 1013 `OVER` 13; unassigned 114 `-`; ops 0 `OK`. Total 4615. `explain web` shows 400, 200, 250, 80, 0 and shared 334.
4. Add `u21,2026-03-30,ops,cpu,120`. Now data 2151 `OVER` 151, web 1208, ml 975, ops 767 `OVER` 267, unassigned 114, total 5215. Add `u01,2026-03-01,web,cpu,101`: the report fails, naming `u01`. In a separate file, give data, ml and web one cpu unit each and `shared` 50 disk units, all on 2026-03-01: data 38, ml 37, web 37.

## Hints

- Do not use fractional numbers for money.
- The rows must add up to the total. Check this in your code.

## Extra challenge

Compare two months and name the records behind each team's biggest increase.
