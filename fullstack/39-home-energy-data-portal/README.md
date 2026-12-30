# 39. Home Energy Data Portal

Build a portal that imports pretend electricity meter readings and compares days. It helps a household see its use without mistaking missing data for zero.

**Time:** about 22–30 hours

Before you start, you should know how to upload and check a text file, group records by date, and draw a simple chart.

## What to build

- A user uploads a CSV file (rows of comma-separated values) with the header `meter,start,kwh`. Times are local hour starts, such as `2027-08-01T00:00`. kWh, a unit of energy, is zero or more.
- A repeated meter and time with the same value is skipped. Report how many rows were added and skipped.
- Any invalid row, another user's meter, or a different value for a saved meter and time rejects the whole file. Name the line.
- A day view shows its total, hours present out of 24, and a line chart. Missing hours break the line. Mark fewer than 24 hours **Incomplete**; a day with none says "No data".
- Comparing two days uses only hours present in both. Show that hour count, both totals, and the second minus the first.
- The server lets users see and import only their own meter. Readings stay after a restart, and simultaneous imports cannot double-count.

Use test accounts Hana (meter M-1) and Ivo (meter M-2).

## Sample readings

Generate one row per hour for M-1:

| Date | 00:00–05:00 | 06:00–17:00 | 18:00–23:00 |
| :--- | ---: | ---: | ---: |
| 2027-08-01 | 0.5 | 1.0 | 2.0 |
| 2027-08-02 | 0.5 | 1.0 | 2.0 |
| 2027-08-03 | 1.0 | 1.5 | 2.5 |

Ranges show first and last hour starts. Leave out 12:00 and 13:00 on 2027-08-02. The main file has 70 data rows. Make a patch file with just those two rows, each 1.0.

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. As Hana, import the main file: 70 added. Daily totals are 27.0, 25.0 (22 hours, Incomplete), and 39.0 kWh. The second chart has a gap.
2. Compare August 1 with August 2: 22 hours, 25.0 and 25.0, difference 0.0. Compare August 1 with August 3: 24 hours, 27.0 and 39.0, difference +12.0. August 4 says "No data".
3. Import the main file again: 0 added, 70 skipped. In two sessions as Hana, import the patch at the same moment. Across both results, 2 rows are added and 2 skipped. August 2 totals 27.0 and is complete.
4. Upload a file whose line 1 is the header, line 2 is `M-1,2027-08-04T00:00,0.5`, and line 3 is `M-1,2027-08-01T00:00,9`. It is rejected at line 3, and August 4 stays empty. From Ivo's session, send a request straight to the server (skipping the page) for M-1 readings. It is rejected. Restart: totals remain 27.0, 27.0, and 39.0.

## Hints

- Meter and hour together identify one reading.
- Check the whole file before keeping any of it.

## Extra challenge

Download the readings for a chosen date range as a CSV file.
