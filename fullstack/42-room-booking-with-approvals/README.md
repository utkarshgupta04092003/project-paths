# 42. Room Booking With Approvals

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Handle requests, approval roles, recurring bookings, and clashes.

## Sample setup

Use a study room, a requester, and an approver. Enter a weekly Monday booking.

## Build and check

1. Show the Monday times awaiting approval and confirm them as one series.
2. Ask for a second booking that overlaps one Monday. Show that exact conflict and keep the original series.
3. Cancel one Monday and check that other dates remain booked.

## Hints

- Store the recurring rule and any changes to particular dates separately.

## Extra challenge

Let an approver approve only the occurrences without conflicts.
