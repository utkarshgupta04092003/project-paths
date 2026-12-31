# 15. Website Session Builder

Build a tool that groups a website's page-view log into visits, called sessions, and reports on each day. It helps a small shop owner see how long people stay and how often they buy.

**Time:** about 9–13 hours

Before you start, you should know window functions (calculations that look at nearby rows, such as the row before) and date-time arithmetic.

## What to build

- Each row has an event ID, visitor, UTC time (to the minute) and page. A repeated event ID counts once; repeats are identical.
- Order each visitor's events by time, then event ID.
- Start a new session when the gap since the previous event is more than 30 minutes, or when the UTC date changes. A gap of exactly 30 continues the session.
- For each session, show visitor, number, start, duration (last time minus first, in minutes), event count, first page and last page.
- A **bounce** is a session with one event. A **purchase session** includes the page `/thanks`.
- Per day (the session's start date), report sessions, different visitors, bounce rate, purchase session rate, and average duration. Show rates as percentages and all three with one decimal, halves up.
- Make the gap limit a setting.

## Sample data

File: [events.csv](events.csv), 25 rows.

```csv
event_id,visitor,time_utc,page
e01,Ana,2027-03-01 09:00,/home
e02,Ana,2027-03-01 09:10,/shop
e03,Ana,2027-03-01 09:40,/cart
e04,Ana,2027-03-01 10:11,/home
e05,Ana,2027-03-01 10:15,/thanks
e06,Ben,2027-03-01 09:05,/home
e07,Ben,2027-03-01 14:00,/shop
e08,Ben,2027-03-01 14:20,/shop
e09,Ben,2027-03-01 14:50,/thanks
e10,Cal,2027-03-01 23:50,/home
e11,Cal,2027-03-01 23:58,/shop
e12,Cal,2027-03-02 00:05,/cart
e13,Cal,2027-03-02 00:20,/thanks
e14,Dee,2027-03-01 12:00,/shop
e15,Dee,2027-03-01 12:00,/home
e16,Dee,2027-03-01 12:30,/cart
e17,Eli,2027-03-02 10:00,/home
e18,Eli,2027-03-02 10:45,/shop
e19,Eli,2027-03-02 10:30,/cart
e20,Ana,2027-03-02 08:00,/home
e21,Ben,2027-03-02 09:00,/thanks
e22,Gus,2027-03-02 11:00,/home
e23,Gus,2027-03-02 11:31,/home
e05,Ana,2027-03-01 10:15,/thanks
e12,Cal,2027-03-02 00:05,/cart
```

## Build and check

1. Load and remove repeats. Expect 23 events.
2. Build sessions. Expect 12: Ana 3, Ben 3, Cal 2, Dee 1, Eli 1, Gus 2. Ana's first lasts 40 with 3 events. Cal splits at midnight into sessions of 8 and 15 minutes. Dee's first page is `/shop`. Eli has one session of 45 minutes, ending on `/shop`.
3. Report by day:

| Day | Sessions | Visitors | Bounce | Purchase | Average |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 03-01 | 6 | 4 | 16.7 | 33.3 | 22.0 |
| 03-02 | 6 | 5 | 66.7 | 33.3 | 10.0 |

4. Set the limit to 31. There are now 10 sessions, because Ana's first two join (75 minutes) and Gus's two join (31 minutes). March 1 shows 5, 4, 20.0, 40.0, 32.6. March 2 shows 5, 5, 40.0, 40.0, 18.2.

## Hints

- First mark each event that starts a session. Then keep a running count of the marks per visitor.
- Compare with the previous event after sorting, not the previous line in the file.

## Extra challenge

Report the three most common page paths, such as `/home > /shop > /cart`, with your own rule for ties.
