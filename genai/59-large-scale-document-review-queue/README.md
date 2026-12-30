# 59. Large-Scale Document Review Queue

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Route difficult cases to people and measure how well simpler cases are handled.

## Sample setup

Use 100 fake forms, including clean photos, low-quality scans, and missing pages.

## Build and check

1. Extract fields and route unclear forms to a person. Record why each case was sent for review.
2. Check a sample of forms the system would accept on its own. Report mistakes and review volume separately.
3. Simulate a failed worker and confirm that forms are still visible and can be retried without duplicate review items.

## Hints

- Use a stable document ID and record every transition.

## Extra challenge

Compare two routing rules using the same workload.
