# 59. Verifiable Data Migration Service

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Copy a live demo dataset, check both versions, and switch reads in stages.

## Sample setup

Use a source with 20,000 sample orders. Create a destination store and write test updates during copying.

## Build and check

1. Copy in batches and check source and destination counts and order totals.
2. Catch up with writes made during copying before sending read traffic to the new store.
3. Inject a mismatch. Block the switch and report the affected batch.

## Hints

- Track a start position for copying and a later position for checking updates.

## Extra challenge

Test switching back with a plan for records written after cutover.
