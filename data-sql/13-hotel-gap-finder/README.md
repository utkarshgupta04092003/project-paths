# 13. Hotel Gap Finder

Build a tool that shows when each room in a small inn is free, and which rooms can take a new stay. It helps the person at the front desk fill empty nights.

**Time:** about 9–13 hours

Before you start, you should know date arithmetic, left joins (which keep rows that have no match), and window functions (calculations across nearby rows).

## What to build

- A stay covers the nights from arrival up to, but not including, departure. So one guest can leave and another arrive on the same day.
- The search window is May 1 to May 15, 2027: the 14 nights May 1–14. Count only the part of a stay inside it.
- Read bookings in ID order. Reject one whose departure is not after its arrival, whose room is unknown, or that shares a night with an already accepted booking of that room.
- A booking with status `cancelled` is skipped: it blocks nothing.
- For every room, list its free periods (nights in a row, merged) as arrival and departure dates, with their lengths.
- Show occupancy: booked nights ÷ 14, one decimal, halves up. Sort rooms by occupancy, highest first, then room number.
- Search: given an arrival date, a number of nights and an optional room type, list the rooms free for every night. Refuse a stay that goes outside the window.

## Sample data

Files: [rooms.csv](rooms.csv), [bookings.csv](bookings.csv). Rooms: 101 double, 102 double, 103 single, 104 family, 105 single. 

```csv
id,room,arrival,departure,status
B01,101,2027-04-28,2027-05-03,confirmed
B02,101,2027-05-03,2027-05-06,confirmed
B03,101,2027-05-08,2027-05-09,confirmed
B04,101,2027-05-12,2027-05-18,confirmed
B05,102,2027-05-02,2027-05-05,confirmed
B06,102,2027-05-04,2027-05-07,confirmed
B07,102,2027-05-05,2027-05-07,confirmed
B08,102,2027-05-09,2027-05-12,cancelled
B09,102,2027-05-10,2027-05-11,confirmed
B10,103,2027-05-01,2027-05-08,confirmed
B11,103,2027-05-09,2027-05-15,confirmed
B12,104,2027-05-06,2027-05-06,confirmed
B13,104,2027-05-10,2027-05-07,confirmed
B14,104,2027-05-07,2027-05-09,confirmed
B15,104,2027-05-01,2027-05-02,cancelled
B16,109,2027-05-01,2027-05-03,confirmed
B17,101,2027-05-06,2027-05-07,cancelled
B18,104,2027-05-13,2027-05-16,confirmed
B19,104,2027-04-25,2027-05-01,confirmed
B20,103,2027-05-07,2027-05-09,confirmed
```

## Build and check

1. Load and validate. Expect 12 accepted, 3 cancelled, and 5 rejected: B06, B12, B13, B16, B20. B19 is accepted but has no night in the window.
2. Find free periods, written as arrival–departure in May days:

| Room | Free periods | Occupancy |
| :--- | ---: | ---: |
| 103 | 8–9 | 92.9 |
| 101 | 6–8, 9–12 | 64.3 |
| 102 | 1–2, 7–10, 11–15 | 42.9 |
| 104 | 1–7, 9–13 | 28.6 |
| 105 | 1–15 | 0.0 |

That is 38 free nights, and 32 of 70 booked (45.7).

3. Search. A double room arriving May 9 for 3 nights gives 101 only. Any room arriving May 7 for 2 nights gives 102 and 105. Arriving May 14 for 2 nights is refused.
4. Change B05 to `cancelled` and reload. B06 is now accepted and B07 is rejected. Room 102 has free periods 1–4, 7–10, 11–15. Rooms 102 and 104 both show 28.6, in that order. The hotel is 30 of 70 booked (42.9).

## Hints

- First make one row for every room and night, then attach bookings.
- Nights in a row share something: compare each date with its position among that room's free nights.

## Extra challenge

Suggest a way to fit a long stay by moving between two rooms once, with the fewest choices left to the guest.
