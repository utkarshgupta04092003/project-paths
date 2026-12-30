# 07. Reading Progress Sync API

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Accept progress from several devices and settle older updates.

## Sample setup

Use one reader and one book. Two devices submit pages 20 and 24 based on the same saved revision.

## Build and check

1. Accept a progress update and return a new revision for the book.
2. Send both sample updates. Document how a conflict is handled and ensure the saved progress does not silently go backward.
3. Send the same update twice. Check that two copies do not create different progress records.

## Hints

- Carry a revision or stable update ID so the server can tell an edit from a retry.

## Extra challenge

Support a deliberate reset that is separate from a normal update.
