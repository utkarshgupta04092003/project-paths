# 34. Stockroom Cycle Count

Build a tool where workers count shelves on a phone and a supervisor checks the differences. It helps a stockroom correct its records without hiding mistakes.

**Time:** about 20–28 hours

Before you start, you should know how to submit forms to a server, check roles, and update several records as one action.

## What to build

- A worker counts one shelf. They enter a whole number, zero or more, for every item. Expected quantities are not shown or sent to the worker. The form works at 360 pixels wide without sideways scrolling.
- A submitted count is **Waiting**. A shelf can have only one Waiting count.
- Each count gets a unique ID on the phone before sending. Sending that ID again creates nothing new.
- The supervisor sees expected quantity, counted quantity, and difference (counted minus expected). Approval sets stock to the counted numbers and records one adjustment for each non-zero difference.
- The supervisor can record units taken from stock, but stock cannot go below zero. If a shelf's stock changed after a count was submitted, approval is refused and the count becomes **Out of date**.
- The server enforces these rules, even for simultaneous requests. Stock, counts, and adjustments stay after a reload or restart.

Use test accounts Marta (supervisor), Kofi, and Lin (workers).

## Sample stock

| Item | Shelf | Expected | Really on the shelf |
| :--- | ---: | ---: | ---: |
| Tape | A | 10 | 10 |
| Gloves | A | 6 | 6 |
| Batteries | A | 5 | 4 |
| Markers | B | 8 | 8 |
| Glue | B | 3 | 2 |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. At 360 pixels wide, Kofi counts shelf A with Batteries blank. It is rejected. Enter 10, 6, and 4. Add a three-second test delay on the server and press Send twice (or send the same request twice). There is one Waiting count.
2. Marta sees differences of 0, 0, and -1, while stock still shows 5 batteries. Lin's new count for shelf A is rejected. From Kofi's session, send an approval straight to the server (skipping the page). It is rejected.
3. In two sessions as Marta, approve the count at the same moment. Batteries become 4, with exactly one adjustment of -1. Restart the server and check again.
4. Lin counts shelf B as Markers 8 and Glue 2. Marta then records one marker taken, leaving 7. Approving Lin's count is refused. Lin counts again as 7 and 2, and Marta approves. Final stock is 10, 6, 4, 7, and 2 in table order. There are two adjustments in total: batteries -1 and glue -1.

## Hints

- A counted number and the official stock number are different records.
- What should the server remember about the shelf when a count arrives?

## Extra challenge

Let a worker finish a count while offline and send it when the connection returns.
