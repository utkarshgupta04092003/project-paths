# 54. Replicated Key-Value Store Lab

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Read and write data across copies and explain what happens when one goes offline.

## Sample setup

Set up three store copies in a local simulation. Write the value Blue at key color.

## Build and check

1. Read the value from every copy once they catch up.
2. Pause one copy, write Green, then resume. Check that the paused copy reaches Green.
3. Try two changes while copies cannot speak. Apply and explain one clear rule for accepted or rejected writes.

## Hints

- Give writes a version and describe the consistency you are aiming for.

## Extra challenge

Measure how long copies take to catch up after a group of updates.
