# 06. Customer Return Report

Measure how many customers come back to buy again, month after month. It helps a small bakery see whether first-time buyers become regulars. ("Return" here means coming back, not sending goods back.)

**Time:** about 11–15 hours

Before you start, you should know date arithmetic, joins, grouped queries, and window functions (calculations across related rows).

## What to build

- Only `done` orders count. Cancelled orders are ignored everywhere.
- A customer's cohort (starting group) is the calendar month of their first done order.
- For each cohort, show how many ordered again 1, 2, and 3 calendar months later, as a count and a percentage. A customer counts once per month. Months may be skipped.
- Show months after the data ends as blank, not 0%.
- Report the repeat rate: customers with at least 2 done orders, out of customers with any.
- Report the median (middle value; average the two middle ones if needed) days from first to second order. Orders on one date are ranked by ID.
- Report the share of revenue from orders after each customer's first.
- With the report date as input, list customers whose last order is more than 60 days old.
- Show percentages with one decimal place, halves up.

## Sample orders

Dates are in 2030. Data ends April 30, which is also the report date.

```csv
id,customer,date,status,total
1,C01,01-05,done,20
2,C01,01-28,done,15
3,C02,01-10,done,30
4,C03,01-15,cancelled,50
5,C03,02-02,done,25
6,C04,01-31,done,10
7,C04,02-01,done,40
8,C01,03-09,done,35
9,C02,02-20,done,30
10,C02,03-21,done,45
11,C05,02-11,done,60
12,C05,04-15,done,20
13,C06,02-27,done,15
14,C07,03-03,done,80
15,C07,03-04,done,5
16,C08,03-30,done,25
17,C08,04-02,done,25
18,C06,03-05,cancelled,15
19,C03,04-18,done,30
```

## Build and check

1. Load 19 orders, adding the year. Expect 17 done orders, total 510. Cohort sizes are January 3, February 3, and March 2.
2. Build the cohort table:

| Cohort | +1 month | +2 months | +3 months |
| :--- | ---: | ---: | ---: |
| January | 2 (66.7%) | 2 (66.7%) | 0 (0.0%) |
| February | 0 (0.0%) | 2 (66.7%) | blank |
| March | 1 (50.0%) | blank | blank |

3. Check the rest. Repeat rate is 7 of 8 (87.5%). Median is 23 days. Later orders are 245 of 510 (48.0%). The inactive list is C04 and C06.
4. Change order 18 to `done`. February +1 becomes 1 (33.3%), repeat rate 100.0%, median 14.5, later revenue 49.5%, and C06 leaves the inactive list.

## Hints

- Number each customer's orders by date before summarizing.
- Create every cohort and month cell first, then fill in counts.
- A month difference is not the same as 30 days.

## Extra challenge

Show the same cohort table for revenue per starting customer.
