# 44. Web Worker Data Lab

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Process a large local dataset while keeping scrolling and input responsive.

## Sample setup

Use a local file with 100,000 rows. Add a category column and a numeric amount.

## Build and check

1. Group and total amounts while a visible control stays responsive.
2. Start a large job and cancel it. Start a second job and show only the second result.
3. Add a malformed row and report its line number without locking the page.

## Hints

- Move heavy work to a browser worker and send progress in batches.

## Extra challenge

Compare chunk sizes and report time and UI responsiveness.
