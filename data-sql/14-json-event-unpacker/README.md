# 14. JSON Event Unpacker

Convert nested order events to typed item rows.

**Time:** about 8–12 hours

Before you start, you should know SQL joins and JSON basics.

## What to build

- Expand items while keeping their one-based positions.
- Require a non-empty SKU and positive integer quantity.
- Classify an absent or empty items array as empty.
- Record rejected rows separately.

## Sample fixture

Use the three JSON lines in [events.ndjson](events.ndjson). Valid and rejected item rows retain event ID and position.

## Build and check

1. List events with items: O1 and O3; report O2 as empty.
2. Extract O1 positions 1 and 2 with SKU P2 and P1 and quantities 2 and 1.
3. Reject O3 position 1 for its zero quantity, and keep O3 position 2, P2 with quantity 3.
4. Aggregate valid quantities: P1=1, P2=5.

## Hints

- Capture the array index before filtering invalid rows.

## Extra challenge

Allow a second input schema that calls quantity count.
