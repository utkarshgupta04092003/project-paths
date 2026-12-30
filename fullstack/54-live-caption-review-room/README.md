# 54. Live Caption Review Room

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Show a simulated caption stream and let reviewers publish timed corrections.

## Sample setup

Simulate a speech caption stream with times and add a wrong word at second 15.

## Build and check

1. Show incoming captions in one viewer while a reviewer sees the same stream.
2. Fix the word and publish a timed correction. Show updated text at the right point.
3. Reconnect a viewer after the change. Restore the right version and current position.

## Hints

- Give each caption a stable ID and save its edits separately.

## Extra challenge

Add two reviewer accounts and a rule for simultaneous edits.
