# 60. End-to-End Knowledge Assistant Lab

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Combine versioned search, cited answers, review queues, and release checks.

## Sample setup

Use two versions of a fictional library knowledge base and twenty queries with expected evidence.

## Build and check

1. Build the index, retrieve passages, and show answers and citations from the chosen version.
2. Flag unsupported answers for review and rerun the checks before switching to the new version.
3. Make the new version fail a key question. Keep the old version available and show what failed.

## Hints

- Record the data, search settings, model, and review state with every release.

## Extra challenge

Add a report that separates search errors, answer errors, and outdated sources.
