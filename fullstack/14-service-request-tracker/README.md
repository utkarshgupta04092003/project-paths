# 14. Service Request Tracker

Before you start, you should know how to build a web form, send requests to a server, and save related records.

## What to build

Let residents file requests and see a history of staff updates.

## Sample setup

Use a fake request for a broken light in Room 14. Give separate accounts to the requester and help desk.

## Build and check

1. File a request and show the same ID and status to both users.
2. Have staff mark it In progress and then Resolved. Show both updates with dates.
3. Reload after each change. Check that a user who can only read it cannot edit its status.

## Hints

- Store status events so the timeline can be rebuilt.

## Extra challenge

Add a way for a requester to reopen a resolved request.
