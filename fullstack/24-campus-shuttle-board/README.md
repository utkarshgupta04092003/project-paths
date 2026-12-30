# 24. Campus Shuttle Board

Build a board where drivers report a shuttle's stop and delay. It helps riders see where each shuttle was last reported and whether that news is still fresh.

**Time:** about 18–24 hours

Before you start, you should know how to send live updates to open pages, place points on a simple drawing, and calculate the time between two moments.

## What to build

- Riders, without signing in, see both shuttles on a simple drawn map and in a list. Show stop, delay, and report time. A shuttle never reported shows **No report** and has no map marker.
- A driver reports only their own shuttle: a listed stop and a delay of 0–30 whole minutes. Zero shows **On time**. Other values are rejected.
- The server stamps each report with its own time. The report received last replaces the earlier one.
- A report is **Old** when more than 120 seconds have passed. At exactly 120 it is still fresh. Old shuttles stay visible with a label.
- The server uses a demo clock that only the coordinator can set. It stands still until changed.
- Open rider pages update within 5 seconds of a report or clock change.
- Reports and the clock stay after a restart.

Use simple test accounts: Ravi (drives S1), Mei (drives S2), and Dana (coordinator).

## Sample stops

| Stop | Map x | Map y |
| :--- | ---: | ---: |
| Library | 100 | 100 |
| Science Hall | 300 | 100 |
| Gate | 500 | 100 |

## Build and check

Keep a rider page open, and use a separate browser session (a window with its own sign-in) for each account.

1. Dana sets the clock to 09:00:00. Both shuttles show No report. Ravi reports Library, delay 0. The rider page shows S1 at Library, On time, 09:00:00, without reloading.
2. At 09:01:00, Mei reports Gate, delay 8, and Ravi reports Science Hall, delay 5. At 09:02:00, Ravi reports Science Hall, delay 0. S1 shows On time at 09:02:00. S2 shows 8 minutes late at 09:01:00.
3. From Ravi's session, send a report for S2 straight to the server (skipping the page). It is rejected. Also send S1 reports with delay 31 and with stop "Pool". Both are rejected, and neither shuttle changes.
4. Set the clock to 09:03:00: neither shuttle is Old. At 09:03:01, only S2 is Old. At 09:04:01, both are. Mei then reports Library, delay 0: S2 is fresh and S1 stays Old. Restart the server and reload: the same stops and labels appear, with the clock at 09:04:01.

## Hints

- Save the report time, and work out Old when you need it.
- Every rider should judge age by the server's clock, not their own device's.
- Feed the map and list from the same data.

## Extra challenge

Give fixed travel times between stops and estimate when each fresh shuttle will reach a rider's chosen stop.
