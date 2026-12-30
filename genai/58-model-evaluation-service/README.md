# 58. Model Evaluation Service

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Schedule repeatable evaluations and track quality changes across models and instructions.

## Sample setup

Use three model configurations and 30 fixed questions with expected facts or fields.

## Build and check

1. Save a named run with its settings, examples, checks, and results.
2. Schedule a later run with the same settings and show case-by-case differences.
3. Make part of a run fail. Retry just those cases and report the incomplete status until they finish.

## Hints

- Store example IDs and scoring rules alongside results.

## Extra challenge

Show changes by category and let a reviewer inspect borderline cases.
