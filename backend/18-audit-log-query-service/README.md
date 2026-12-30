# 18. Audit Log Query Service

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Store change records and page through them in a stable order.

## Sample setup

Use eight sample changes across two users. Give several changes the same time.

## Build and check

1. Filter by user and return a stable order using a record ID to break ties.
2. Read the first page, add a newer record, and continue from the returned position without repeating records.
3. Try an invalid time range or page marker. Return a readable error.

## Hints

- Use an ordered pair of time and ID for both sorting and the page marker.

## Extra challenge

Add an export for a fixed time range.
