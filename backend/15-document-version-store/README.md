# 15. Document Version Store

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Save revisions and let clients read or restore a specific version.

## Sample setup

Save a note as Draft, Revised, then Final under one document ID.

## Build and check

1. Read the latest note and confirm that it is Final. Fetch each revision by its own ID.
2. Restore Draft. Check that it is now current and all earlier revisions are still readable.
3. Ask for a revision that belongs to another document. Return a clear error.

## Hints

- Make a restore create a new version instead of replacing an old one.

## Extra challenge

Show a short comparison between any two versions.
