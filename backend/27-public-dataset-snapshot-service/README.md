# 27. Public Dataset Snapshot Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Keep named versions of a dataset and compare changes between them.

## Sample setup

Use a dataset with Park and Hall. In version 2, rename Hall and add Library.

## Build and check

1. Publish version 1 and fetch it by name.
2. Publish version 2 and show one renamed row and one added row in the comparison.
3. Try to change a published version. Keep its old rows available by name.

## Hints

- Compare versions using a stable row ID rather than a row name.

## Extra challenge

Mark one version current without deleting previous versions.
