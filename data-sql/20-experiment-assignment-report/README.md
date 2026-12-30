# 20. Experiment Assignment Report

Build the report for an A/B test: half the users saw the old signup page (`control`) and half a new one (`trial`), and you compare how many bought. It helps a team avoid choosing a winner from dirty data.

**Time:** about 10–15 hours

Before you start, you should know joins, distinct counts (counting each thing once) and percentages.

## What to build

- A user's assignment is their earliest `assign` event by `pos`. A later repeat of the same variant changes nothing.
- Exclude users who were assigned both variants, staff users, and users never assigned. List the first two groups with the reason.
- A purchase counts only if it comes after the assignment (higher `pos`) and its day is at most the assignment day + 7.
- A `refund` cancels its whole order, whenever it arrives.
- A converter is a user with at least one counted, unrefunded purchase. Revenue is the sum of those purchases.
- Per variant, show users, converters, conversion rate, and revenue per user (all eligible users), then trial minus control in percentage points.
- Repeat this per platform. If either variant has fewer than 3 users, show `too few` instead of rates, revenue per user and difference.
- Calculate exactly; show rates and differences with one decimal, halves up.

## Sample data

Files: [users.csv](users.csv), [events.csv](events.csv). Web users: U01, U02, U05, U07, U09, U11, U13. All others use the app. Only U09 is staff. Days are plain numbers.

```csv
pos,day,user,event,variant,order_id,cents
1,1,U01,buy,,O01,500
2,1,U01,assign,control,,
3,1,U02,assign,control,,
4,1,U03,assign,control,,
5,1,U04,assign,trial,,
6,1,U05,assign,trial,,
7,2,U06,assign,trial,,
8,2,U07,assign,control,,
9,2,U08,assign,control,,
10,2,U09,assign,trial,,
11,2,U10,assign,trial,,
12,2,U11,assign,trial,,
13,2,U07,assign,trial,,
14,3,U02,buy,,O02,900
15,3,U02,buy,,O03,600
16,3,U04,buy,,O04,1200
17,3,U05,buy,,O05,800
18,3,U12,assign,control,,
19,4,U05,refund,,O05,
20,4,U07,buy,,O06,1000
21,4,U09,buy,,O07,5000
22,4,U11,buy,,O08,700
23,4,U11,buy,,O09,300
24,5,U10,assign,trial,,
25,5,U11,refund,,O09,
26,5,U14,assign,control,,
27,6,U13,buy,,O10,400
28,8,U03,buy,,O11,700
29,9,U06,buy,,O12,400
30,10,U08,buy,,O13,300
31,10,U10,buy,,O14,1500
32,10,U12,buy,,O15,200
```

## Build and check

1. Assign users. Control has 6 (U01, U02, U03, U08, U12, U14) and trial 5 (U04, U05, U06, U10, U11). U07 (both variants) and U09 (staff) are excluded.
2. Find converters. Control: U02, U03, U12. Trial: U04, U06, U11. U01 bought too early; U08 and U10 too late.
3. Report: control 50.0%, 400 revenue per user; trial 60.0%, 460; difference +10.0. App: control 50.0%, trial 66.7%, difference +16.7. Web: `too few`.
4. Change the limit to 8 days. U08 and U10 convert. Control is 66.7% and 450; trial 80.0% and 760; difference +13.3. App difference is +25.0.

## Hints

- Build one row per eligible user first, with a yes/no conversion and a revenue total.
- Average those rows; averaging raw events counts repeat buyers twice.

## Extra challenge

Generate a much larger test with a known true difference, and add a 95% confidence interval (the likely range of the real difference).
