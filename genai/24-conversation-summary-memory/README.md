# 24. Conversation Summary Memory

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Keep a compact summary and let users correct or remove remembered facts.

## Sample setup

Use a trial chat where a student first prefers morning study, then changes to evenings.

## Build and check

1. Save a short summary and answer a later question using it.
2. Correct the preference to evenings and check that later answers use the corrected fact.
3. Delete the preference, start a fresh chat from the saved summary, and check that it stays forgotten.

## Hints

- Give saved facts IDs so corrections replace the right item.

## Extra challenge

Show a history of memory edits and who made each one.
