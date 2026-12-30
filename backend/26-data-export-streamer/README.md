# 26. Data Export Streamer

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Stream a large dataset and stop work when the client disconnects.

## Sample setup

Use 100,000 sample orders with an ID, date, and amount.

## Build and check

1. Stream a CSV export and check the first row appears before the last row is ready.
2. Count the exported orders and confirm the final order ID.
3. Close the client partway through a new export. Stop reading records and release the job.

## Hints

- Read and write a small batch at a time.

## Extra challenge

Add a date filter and report the count of exported rows.
