# 42. Dataset Review Assistant

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Suggest labels for sample data, then send unclear examples to a reviewer.

## Sample setup

Use 30 fictional feedback comments with labels such as facilities, scheduling, and unclear.

## Build and check

1. Let a model suggest a label and a short quote for each comment.
2. Send uncertain cases to a reviewer. Save the suggested and final labels separately.
3. Give a comment that fits two labels. Let the reviewer use your stated rule or mark it ambiguous.

## Hints

- Keep a few trusted examples for checking suggestions when instructions change.

## Extra challenge

Measure how often reviewers agree with each suggestion label.
