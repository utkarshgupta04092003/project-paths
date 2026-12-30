# 49. Visual Rules Editor

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Let users assemble nested conditions and preview which sample rows match.

## Sample setup

Use orders with Region, Amount, and Status columns.

## Build and check

1. Build Amount above 100 AND Status is Open. Check that rows missing either rule do not match.
2. Add an OR branch for Region is North AND Amount above 200. Check both branches separately.
3. Remove a rule from an empty branch. Keep the editor usable and explain how incomplete rules are handled.

## Hints

- Represent groups as nested data so moving a rule does not change its meaning by accident.

## Extra challenge

Save a rule set and reuse it on another file with the same columns.
