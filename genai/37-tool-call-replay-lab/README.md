# 37. Tool Call Replay Lab

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Record a demo assistant's tool requests and replay them against fixed sample results.

## Sample setup

Use a read-only demo timetable lookup. Record a valid request, an invalid time, and a timeout.

## Build and check

1. Save the arguments, result, and displayed answer for each run.
2. Replay the saved cases with fixed tool responses and compare the app's behavior.
3. Remove one response from the replay set. Stop that case with a clear error rather than calling a real tool.

## Hints

- Keep replay records apart from live tool access.

## Extra challenge

Compare calls from two models using the same replay cases.
