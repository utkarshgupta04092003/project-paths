# 44. Web Worker Data Lab

Build a sales data page that helps an analyst total a large file while the page keeps responding to typing and scrolling.

**Time:** about 14–20 hours

Before you start, you should know how to read a local file, group and total records, and write code that finishes later. You will use a web worker (code running apart from the page's controls).

## What to build

- Let users choose a CSV file (comma-separated text) with the header `id,category,amount`. Show its first 1,000 rows in a scrolling list.
- On Run, total amounts and count rows for each category, plus overall. Include only amounts at or above a chosen minimum from 1 to 10, starting at 1. Reject other values without starting a job.
- Do the checking and totalling in a worker. Show rows processed, which never goes backwards. A “Slow mode” switch pauses 100 milliseconds after every 1,000 rows, so you can test cancelling.
- Cancel stops the job and shows “Cancelled”. Starting a job clears old totals and replaces any running job. A replaced job must never update the page.
- Every row needs three fields, a non-empty category, and a whole-number amount from 1 to 10. At the first bad row, stop, report its line number, and show no totals. A header alone gives “No rows”.
- Support keyboard use and fit 360 pixels wide.

## Sample data

Generate IDs 1 to 100000 in order. Categories repeat `Books`, `Games`, `Music`, `Tools`. Amounts repeat 1 to 10. The first five rows after the header are:

`1,Books,1`, `2,Games,2`, `3,Music,3`, `4,Tools,4`, `5,Books,5`

Make a bad copy where ID 50001 has amount `oops`. Make another file holding only the header.

## Build and check

1. Load the good file and Run. Expect Books 125,000, Games 150,000, Music 125,000, and Tools 150,000, each from 25,000 rows. The overall total is 550,000.
2. Turn on Slow mode and Run. While it works, scroll the list and type in the minimum box, then Cancel. No totals should appear. Run with minimum 1, and before it finishes, run with minimum 6. Only the second result may appear: Books 80,000 (10,000 rows), Games 120,000 (15,000), Music 80,000 (10,000), Tools 120,000 (15,000), overall 400,000.
3. Run the bad copy. Expect an error at line 50002, counting the header as line 1, and no totals. Run the header-only file for “No rows”. Run the good file with minimum 1 again and check for 550,000.
4. Try minimum 11 and expect rejection. Using only the keyboard at 360 pixels wide, start a slow job and cancel it.

## Hints

- Give every job a number and ignore messages from any other number.
- A worker busy in one long loop cannot hear a cancel message. Work in batches.

## Extra challenge

Run with several batch sizes and report total time and how long the page took to react to a click.
