# 40. Model Routing Playground

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Choose between models by task type and compare quality, time, and cost on sample inputs.

## Sample setup

Use 20 sample requests split between simple field extraction and longer summaries. Try two models or local configurations.

## Build and check

1. Send each request to the model chosen by a written rule and record the choice.
2. Compare the results with using one model for all tasks. Track correct answers and time per task.
3. Make one model unavailable. Apply a clear fallback and report when it was used.

## Hints

- Set the quality checks before comparing speed or cost.

## Extra challenge

Change the rule using one set of examples and test it on a separate set.
