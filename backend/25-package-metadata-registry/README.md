# 25. Package Metadata Registry

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Publish versions and resolve version ranges against a small catalog.

## Sample setup

Use demo packages Shelf 1.0.0, 1.2.0, and 2.0.0.

## Build and check

1. Publish all versions and list them in version order.
2. Resolve a range covering 1.x and check that it picks 1.2.0.
3. Try publishing 1.2.0 again with different details. Reject it and keep the original entry.

## Hints

- Write rules for version ordering and ties before adding range support.

## Extra challenge

Mark a version as withdrawn and show how existing references behave.
