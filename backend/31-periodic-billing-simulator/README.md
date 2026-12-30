# 31. Periodic Billing Simulator

Build an API that makes pretend monthly invoices for subscribers. It helps a small club check that nobody is billed twice.

**Time:** about 8–12 hours

Before you start, you should know how to work with dates, save related records in one step, and use a unique key to block duplicates.

## What to build

- There is one plan of 100 points a month. Points are pretend money. `POST /subscribers` takes `subscriberId` and `startDate` and returns `201`. Return `409` for a used ID, and `400` for an empty ID, an invalid date, or a day of the month above 28.
- Period 1 starts on the start date at 00:00:00 UTC. Each period ends one calendar month later, where the next begins. A period has ended when the time reaches its end.
- `POST /billing/run` creates invoices for all ended periods that need one, oldest first. It returns `200` with `created`, a list of only the new invoices.
- `POST /subscribers/{id}/pause` and `/resume` return `200`, even if nothing changes. A period is skipped forever if the subscriber was paused at its start, including a pause made at that exact moment. Pausing later does not change that period's bill.
- `GET /subscribers/{id}/invoices` returns `200` with `invoices`, each with `invoiceId`, `periodStart`, `periodEnd`, and `amount`, oldest first. Pause, resume, and this request return `404` for an unknown subscriber.
- One subscriber and period never get two invoices, even after a restart or with runs at the same time.
- For testing, the run accepts `failAfter`, a whole number of 1 or more. After saving that many new invoices, it stops and returns `500`. If fewer are due, it succeeds.
- Let your tests set the current time and hold it still.

## Sample subscribers

| Subscriber ID | Start date | Create it in |
| :--- | ---: | ---: |
| asha | 2030-01-01 | Step 1 |
| omar | 2030-01-15 | Step 4 |

## Build and check

1. First bill. Set the time to 2029-12-31 09:00 and create `asha`. Creating her again returns `409`. A start date of 2030-01-31 with a new ID returns `400`. Run at 2030-01-31 23:59:59: nothing is created. Run at 2030-02-01 00:00: one invoice of 100 is created, for January 1 to February 1.
2. Repeat. Run again. `created` is empty, and the list shows the same single `invoiceId`.
3. Pause. At 2030-02-10, pause `asha`. Run at 2030-03-01 and get the February invoice. Resume at 2030-03-05. Run at 2030-05-01. Only the April invoice (April 1 to May 1) is created. March is skipped. Her three invoices total 300. Pausing `nobody` returns `404`.
4. Crash and race. Still at 2030-05-01, create `omar`. Run with `failAfter` 1 and get `500`. He has one invoice, starting January 15. Restart, then send five runs together. All return `200`, and their `created` lists hold two invoices in total. `omar` has three, starting January 15, February 15, and March 15.

## Hints

- To know whether someone was paused on an old date, one current flag is not enough.
- The subscriber ID plus the period start can identify an invoice.

## Extra challenge

Add a second plan. A plan change takes effect from the next period, never the current one.
