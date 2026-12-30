# 43. Prompt Change Test Bench

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Run the same tasks after an instruction change and identify new failures.

## Sample setup

Use two sets of instructions for drafting help replies and a fixed set of 20 fictional cases.

## Build and check

1. Run both versions on the same cases and save the raw replies and checks.
2. Introduce a change that removes citations. Report which cases lose required evidence.
3. Run the test again and keep the inputs, model settings, and selected version visible.

## Hints

- Use hard checks for exact rules and a small review rubric for wording.

## Extra challenge

Tag cases by topic and show which topics regressed.
