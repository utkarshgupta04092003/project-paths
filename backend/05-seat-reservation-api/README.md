# 05. Seat Reservation API

Build an API that reserves seats for a school event. Even if two people ask at the same time, only one can reserve a seat.

**Time:** about 6–10 hours

Before you start, you should know how to build a JSON API and save changes in a database.

## What to build

- Give each event its own list of seats. Show which seats are free and which are reserved.
- Accept a request for one or more seats for one event. Return a reservation ID when all requested seats are free. Reject an empty list, repeated seat labels, and seats outside the event.
- If any requested seat is already reserved, return HTTP 409 and reserve none of the requested seats.
- Allow a reservation to be canceled by its ID in the local demo. Make all its seats free again. Return an error for an unknown ID. Canceling twice should leave the same seats free as canceling once.
- Keep reservations after a restart. Prevent double booking even when requests reach the server together.

## Sample event

The Friday Show has three seats named A1, A2, and A3. The Saturday Show can use the same labels because it is a separate event.

## Build and check

1. Book A1 for the Friday Show. Check that A1 is reserved on Friday and still free on Saturday.
2. Request A1 and A2 together for Friday. Check for a conflict and confirm that A2 is still free.
3. Send two requests for Friday's A2 at the same time. Check for one success and one conflict. Reload the seat list and check that only one reservation holds A2.
4. Restart the server and check that the reservations remain. Cancel the A1 reservation and book A1 again.

## Hints

- Treat an event ID and seat label together as the seat's identity.
- Use a database rule or a transaction, a group of changes that saves all at once, to protect the final booking.

## Extra challenge

Let a user hold a free seat for five minutes before confirming. Once the hold expires, someone else should be able to reserve the seat.
