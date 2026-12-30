# 58. Large Event Store Migration

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Move event formats in stages and compare old and rebuilt views.

## Sample setup

Use two versions of an order event where version 2 adds an optional note.

## Build and check

1. Build a view that can read both versions and shows a useful result for older events.
2. Convert a batch and compare the new view to the original counts, status, and totals.
3. Stop the migration halfway through and resume without applying any event twice.

## Hints

- Wrap old and new data in one versioned reader during the change.

## Extra challenge

Run both views on the same ongoing sample events and flag any differences.
