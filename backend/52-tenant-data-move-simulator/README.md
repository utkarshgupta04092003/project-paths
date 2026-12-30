# 52. Tenant Data Move Simulator

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Move one team's demo data between storage partitions while requests continue.

## Sample setup

Use Team A and Team B on one storage partition. Move Team A while sample requests continue.

## Build and check

1. Copy Team A's rows and keep matching a sample count and total.
2. Write a new Team A record while the copy is running. Make sure it is present after switching reads.
3. Stop the move before switching. Keep Team A readable at the original location and keep Team B in place.

## Hints

- Write the move as stages with a saved progress record.

## Extra challenge

Test a rollback after switching while retaining post-switch changes.
