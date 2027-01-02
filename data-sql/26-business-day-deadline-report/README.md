# 26. Business Day Deadline Report

Build a report that gives every customer request a due date, counting only working days, and shows which ones are late. It helps a support team that has offices with different holidays.

**Time:** about 9–13 hours

Before you start, you should know joins, date handling and window functions (calculations over neighbouring rows) or subqueries.

## What to build

- Make a **calendar table**: one row per office and date from 2027-03-01 to 2027-04-16, marked as a business day or not. Saturdays, Sundays and that office's holidays are not. A holiday on a weekend, or listed twice, changes nothing more.
- The start date is the received date. If the request arrives on a non-business day, or after 17:00, the start date is the next business day. Exactly 17:00 is not after.
- The due date is the Nth business day after the start date, where N comes from the request type.
- A report takes a report date. A closed request is `on time` if closed on or before the due date, otherwise `late`. An open request is `overdue` if the report date is after the due date, otherwise `open`.
- Days late is the number of business days after the due date, up to and including the close date (or report date).
- Reject an unknown office or type, or a close date before the received date.

## Sample data

Files: [holidays.csv](holidays.csv), [types.csv](types.csv), [requests.csv](requests.csv). 2027-03-01 is a Monday.

## Build and check

1. Build the calendar. From 2027-03-01 to 2027-03-31, North has 20 business days and South has 21.
2. Find due dates. Expect 15 accepted and 2 rejected (R16, R17). R02 is due 03-11 and R03 is due 03-12. R04, from the other office, is due 03-11. R14 starts on 03-23 and is due 03-26. R15 is due 04-02.
3. Report with date `2027-03-31`:

| Status | Requests | Days late |
| :--- | ---: | ---: |
| on time | R01, R03, R05, R06, R14 | none |
| late | R02, R04, R09, R10 | 1, 1, 1, 2 |
| overdue | R07, R08, R11 | 9, 10, 4 |
| open | R12, R13, R15 | none |

4. Add a North holiday on 2027-03-10 and run again without changing any query. R02 is now `on time` (due 03-12), R05 is due 03-11 and R07 has 8 days late. There are 6 on time and 3 late. South results do not change.

## Hints

- Number each office's business days 1, 2, 3 and so on. "Add N business days" becomes adding N to a number.
- Decide the start date in one step, before you look at the type.
- Dates with no number of their own need the number of the business day before them.

## Extra challenge

Let a request be paused while waiting for the customer. Paused business days move the due date later. Write the rules for a pause that starts or ends on a holiday.
