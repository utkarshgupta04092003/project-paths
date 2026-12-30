# 57. Bounded Tool Workflow Assistant

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Plan work with a small set of read-only tools and recover when one returns an error.

## Sample setup

Give the model two read-only tools for a fictional event: schedule lookup and room capacity lookup.

## Build and check

1. Ask for an event time and whether its room fits ten people. Check both tool results in the answer.
2. Make the capacity lookup fail. Show the time and clearly mark the capacity as unverified.
3. Send a proposed call to an unknown tool. Reject it and keep the allowed call log.

## Hints

- Keep an explicit list of permitted tools and verify their inputs in the app.

## Extra challenge

Add a limit on the number of calls and show when it is reached.
