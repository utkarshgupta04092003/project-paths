# 41. Batch Data Reconciliation Service

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Compare two source files and report missing or conflicting records.

## Sample setup

Use File A with order IDs 1, 2, and 3. Use File B with IDs 1, 2, and 4 and a new amount for 2.

## Build and check

1. Match records by ID and list 3 as only in A and 4 as only in B.
2. Report the amount difference for 2 and keep matching record 1 out of the change list.
3. Put ID 2 in one file twice. Flag the duplicate instead of taking a random row.

## Hints

- Check ID uniqueness before comparing the files.

## Extra challenge

Compare files too large to hold in memory at once.
