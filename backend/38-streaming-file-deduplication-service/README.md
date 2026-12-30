# 38. Streaming File Deduplication Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Recognize repeated files and release saved copies when they are unused.

## Sample setup

Use files A and B with identical contents and file C with different contents.

## Build and check

1. Upload all three. Show three file records but only two saved contents.
2. Remove A. Confirm B still downloads. Remove B and allow the shared content to be cleaned up.
3. Interrupt an upload and check that no ready record points to the partial data.

## Hints

- Track file records separately from saved content. Confirm that two files match before reusing content.

## Extra challenge

Test two uploads of the same file at once.
