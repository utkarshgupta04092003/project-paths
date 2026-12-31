# 08. Daily Data Pipeline

Build a pipeline (a chain of loading steps) that turns daily order files into shop totals. It helps a shop group trust its numbers even when files are late, corrected, or broken.

**Time:** about 16–22 hours

Before you start, you should know database transactions (changes that all happen or none do), updating existing rows, and running a program with a date argument.

## What to build

- One command loads the file for a given date, keeps current orders, and refreshes totals by sale date and shop.
- An amount must be digits only. Zero cancels an order, which is kept but left out of totals. A total with no active orders has no row.
- For a repeated order ID, the newest file date wins, whatever the load order. Within one file, the last line wins.
- Save bad rows with file, line, and reason. If more than 20% of rows are bad, the whole file fails and no orders or totals change.
- Rerunning a file never duplicates orders, totals, or bad rows. Two simultaneous runs of one date give the same result as one.
- Keep a log of every run: file date, status, rows read, accepted, repeated, and bad.
- A range command loads dates in order, reports missing or failed ones, and continues.
- A test switch stops a run after orders are written but before totals. Nothing from that run's data may stay.

## Sample files

Name each file `orders-DATE.csv`, such as `orders-2030-07-01.csv`. Each has the header `order_id,sale_date,shop,amount`. Sale dates are written `07-01` here; use year 2030.

| File 07-01 | File 07-02 | File 07-03 | File 07-04 |
| :--- | :--- | :--- | :--- |
| A1,07-01,North,500 | B1,07-02,North,300 | C1,07-03,North,650 | D1,07-04,North,800 |
| A2,07-01,North,700 | B2,07-02,South,900 | A3,07-01,South,0 | D2,07-04,South,-5 |
| A3,07-01,South,400 | A2,07-01,North,750 | C2,07-03,South,200 | D3,07-04,South,x |
| | B4,07-02,North,100 | C1,07-03,North,600 | |
| | B3,07-02,South,abc | B1,07-02,North,350 | |

Each column is one file, read top to bottom.

## Build and check

1. Load July 1: North has 2 orders, 1200; South 1, 400. Load July 2: it succeeds with 1 bad row. July 1 North becomes 1250. July 2 North is 2 orders, 400; South 1, 900.
2. Run July 3 with the test switch and confirm nothing changed. Run normally. Log 5 read, 4 accepted, 1 repeated. July 1 South disappears. July 2 North is 450; July 3 North 600, South 200. Overall: 7 active orders, 3400.
3. Empty the database and load July 3, 1, then 2. Totals match step 2.
4. Run the range July 1 to 5. July 4 fails (2 of 3 bad), July 5 is missing, and totals stay. Change D2 to 100 and D3 to 200, then rerun July 4: 10 active orders, 4500.

## Hints

- Store which file each current order came from.
- Rebuilding affected totals is safer than adding differences.

## Extra challenge

Schedule the command to run each day and show a warning when yesterday's file is missing.
