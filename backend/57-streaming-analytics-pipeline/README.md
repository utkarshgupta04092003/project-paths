# 57. Streaming Analytics Pipeline

Build a service that turns a stream of orders into live totals per minute and region. It helps a sales team trust a dashboard even when events arrive twice or late.

**Time:** about 14–20 hours

Before you start, you should know how to work with UTC times, group records into totals, and update stored totals safely from parallel requests.

## What to build

- `POST /events` takes `eventId`, `eventTime`, `region` (`north` or `south`), and `amount` (a whole number above 0). Return `200` with `result`: `accepted`, `duplicate`, or `late`. Return `400` for bad fields or an event time after the server time.
- A window covers one minute, including its start and excluding its end. Group by `eventTime`, not arrival time.
- A window is `final` once server time reaches 2 minutes after its end; before that it is `open`. A new event for a final window is `late`. Save it, but do not count it.
- Check the ID first. A repeated ID with the same fields is `duplicate`, even if it was late before. With different fields, return `409`.
- `GET /windows/{start}` returns `200` with `state` and, for each region with events, `region`, `count`, and `total`. An empty window has an empty list. A start that is not a whole minute returns `400`. `GET /late` returns `200` with the late events.
- Keep IDs and totals after a restart. Let tests set the server time.

## Sample orders

All times are on 2026-03-02, UTC. Set the server to "Send at" before each request.

| ID | Event time | Region | Amount | Send at |
| :--- | ---: | ---: | ---: | ---: |
| o1 | 10:00:05 | north | 100 | 10:00:06 |
| o2 | 10:00:40 | south | 200 | 10:00:41 |
| o3 | 10:00:59 | north | 50 | 10:01:00 |
| o4 | 10:01:00 | north | 300 | 10:01:01 |
| o5 | 10:00:30 | south | 70 | 10:02:00 |
| o6 | 10:00:10 | north | 999 | 10:03:00 |

## Build and check

1. Count. Send `o1`–`o4`. Window 10:00 has north 2 orders, total 150, and south 1, total 200. Window 10:01 has north 1, total 300.
2. Accept a delay. Send `o5`: `accepted`. Window 10:00 is `open` and south is now 2, total 270.
3. Close the window. At 10:02:59 it is `open`; at 10:03:00 it is `final`. Resend `o2`: `duplicate`. Change its amount to 201: `409`. Send `o6`: `late`. Send it again: `duplicate`. `/late` has one event, and totals are unchanged. An event timed 10:03:30 returns `400`.
4. Restart and load. Restart, set 10:06:00, and resend `o1`–`o5`: all duplicates. Generate IDs `g0`–`g5999`: time is 10:05:00 plus `i mod 60` seconds, amount 1, north for even `i`, south for odd. At 10:06:00, send each twice, in mixed order, from 10 senders. Get 6,000 accepted and 6,000 duplicate. Window 10:05 has 3,000 orders and total 3,000 in each region.

## Hints

- Two copies of an event may arrive at the same moment.
- Save the ID and change the total together.

## Extra challenge

Rebuild all totals from saved events into a daily file, then compare it with the live report.
