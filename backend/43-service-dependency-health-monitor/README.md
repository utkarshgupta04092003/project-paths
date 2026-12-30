# 43. Service Dependency Health Monitor

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Separate a failed service from the ones that only depend on it.

## Sample setup

Set up demo services Catalog, Orders, and Data. Orders depends on Data. Catalog uses its own records.

## Build and check

1. Report all three as available when checks succeed.
2. Stop Data. Mark it down and show Orders as affected by a dependency. Keep Catalog available.
3. Restart Data and check that both the direct outage and its effect clear.

## Hints

- Record which service failed a direct check and which ones depend on it.

## Extra challenge

Show the path from each affected service to its failed dependency.
