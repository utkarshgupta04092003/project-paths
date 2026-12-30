# 13. Hotel Gap Finder

Show consecutive free nights in a small inn.

**Time:** about 8–12 hours

Before you start, you should know date arithmetic and left joins.

## What to build

- Use half-open date ranges including arrival and excluding departure.
- Keep rooms with no bookings.
- Merge adjacent free nights into one interval.
- Reject an invalid date range.

## Sample fixture

Rooms A and B. Search May 1–8, 2026. A is booked May 2–4 and May 5–6; B has no bookings. Dates represent nights.

Download the starter data from [rooms.csv](rooms.csv), [bookings.csv](bookings.csv).

## Build and check

1. Expand the search into seven nights per room.
2. Show A available on May 1, 4, 6 and 7.
3. Group A into [May 1,2), [May 4,5), [May 6,8), and B into [May 1,8).
4. Filter to at least two nights: A keeps the last interval; B keeps its interval.

## Hints

- Assign each open night a group key from the date and its sequence number.

## Extra challenge

Show the longest available period per room across a month.
