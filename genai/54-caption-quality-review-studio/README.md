# 54. Caption Quality Review Studio

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Compare speech captions with human edits and report where errors cluster.

## Sample setup

Record a short sample with names, numbers, and a long pause. Write a reference transcript.

## Build and check

1. Show timed model captions and let a reviewer correct a name or a number.
2. Compare draft captions with reviewed captions and group errors by type or time range.
3. Check a caption whose end time precedes its start. Mark it for review and keep other captions usable.

## Hints

- Store the original caption, corrected text, and times separately.

## Extra challenge

Compare two captioning configurations on the same recordings.
