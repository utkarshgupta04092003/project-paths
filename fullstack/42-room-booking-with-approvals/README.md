# 42. Room Booking With Approvals

Build a booking system where people request a room, once or weekly, and an approver decides. It helps a school or club avoid double bookings.

**Time:** about 30–42 hours

Before you start, you should know how to work with dates and times, check user roles on a server, and save several related records as one action.

## What to build

- A requester picks a room, first date, start time, end time, and number of weeks (1 to 10). This creates one **series** with one booking per week. The end must be after the start.
- Each booking is **Pending**, **Approved**, **Rejected**, or **Cancelled**. The approver approves or rejects all Pending bookings in a series together. Rejection needs a reason.
- Two bookings **clash** when they share a room and date and their times overlap. One ending exactly when another starts is not a clash.
- Only Approved bookings hold the room. A new request that clashes with any of them is refused completely, listing each clashing date.
- Pending requests may overlap each other. An approval that would now clash changes nothing and lists the dates.
- A requester can cancel one Pending or Approved date of their own. Other dates stay unchanged, and the cancelled time is free again.
- The server enforces roles and clash rules, even for simultaneous actions. Data survives a restart.

Use test accounts for Mei and Tariq (requesters) and Dana (approver).

## Sample requests

All use the Study Room in 2027. March 1 is a Monday.

| Request | Person | First date | Time | Weeks |
| :--- | ---: | ---: | ---: | ---: |
| A | Mei | 2027-03-01 | 10:00–11:00 | 4 |
| B | Tariq | 2027-03-22 | 10:30–11:30 | 2 |
| C | Tariq | 2027-03-01 | 11:00–12:00 | 4 |
| D | Tariq | 2027-03-08 | 10:00–11:00 | 1 |
| E | Mei | 2027-03-29 | 14:00–15:00 | 1 |
| F | Tariq | 2027-03-29 | 14:30–15:30 | 1 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Mei submits A. Dana sees Pending bookings on March 1, 8, 15, and 22. From Mei's session, send an approval straight to the server (skipping the page). It is rejected. Dana approves the series, giving four Approved bookings.
2. Tariq submits B. It is refused, listing only 2027-03-22, and nothing from B is saved, including March 29. He submits C, and Dana approves it. There is no clash because C starts when A ends.
3. Mei cancels March 8. Her other three dates stay Approved. Tariq submits D, which is now accepted, and Dana approves it. Restart the server: A still has three Approved and one Cancelled booking.
4. Mei submits E and Tariq submits F. Both are Pending. In two sessions as Dana, approve E in one and F in the other at the same moment. Exactly one becomes Approved. The other stays Pending and reports a clash on 2027-03-29.

## Hints

- Keep a record for each date, linked to its series.
- What could another approval change between your clash check and your save?

## Extra challenge

Let Dana approve only the non-clashing dates of a series, after showing which dates will stay Pending.
