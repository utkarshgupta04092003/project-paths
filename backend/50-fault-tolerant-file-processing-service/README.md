# 50. Fault-Tolerant File Processing Service

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Retry partial batches and keep a record of files that need manual review.

## Sample setup

Use a batch containing three valid sample files and one unreadable file.

## Build and check

1. Process the good files and record progress for each file.
2. Stop the worker during the second file. Restart and finish without duplicating the first completed result.
3. Mark the broken file for review after your retry limit and finish processing the rest.

## Hints

- Track file results separately from the batch's overall state.

## Extra challenge

Let a reviewer replace one file and retry just that entry.
