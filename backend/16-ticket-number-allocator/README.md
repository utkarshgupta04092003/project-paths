# 16. Ticket Number Allocator

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Give out unique numbers while many workers request them together.

## Sample setup

Use two workers and one ticket sequence starting at 100.

## Build and check

1. Request tickets from both workers together. Confirm that each number is unique.
2. Restart the service and request another ticket. Check that it continues from saved state.
3. Make one allocation fail before it completes. Document and check how any skipped number is handled.

## Hints

- Let shared storage assign the number in one step.

## Extra challenge

Keep separate number sequences per event.
