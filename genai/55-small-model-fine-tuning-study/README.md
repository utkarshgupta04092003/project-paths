# 55. Small Model Fine-Tuning Study

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Train on synthetic examples and measure changes on a separate set of tasks.

## Sample setup

Use a small trainable model and synthetic examples that turn requests into named fields. Reserve a separate evaluation set.

## Build and check

1. Record the starting model's exact-field scores before training.
2. Fine-tune on the training examples and measure the same scores on the reserved set.
3. Check whether any evaluation request was also in training. Remove the overlap and rerun the comparison if needed.

## Hints

- Save the data split, settings, and both results so a classmate can repeat the experiment.

## Extra challenge

Compare gains for common and rare field types.
