# 14. Release Artifact Manifest

Promote a single build artifact through staging and production.

**Time:** about 9–13 hours

Before you start, you should know CI stages and archive tools.

## What to build

- Write a manifest with version, build ID and a standard digest.
- Promote the same bytes after a staging check.
- Reject missing manifests or digest mismatches.
- Prevent replacing an existing version with different bytes.

## Sample fixture

Make archive A with text version=1 and build ID B1. Archive B changes the text to version=2 and uses build ID B2. Simulate all environments as local directories.

## Build and check

1. Build A and record a digest through a standard library.
2. Stage A and verify its manifest and smoke output version=1.
3. Promote A and compare bytes with the staging copy.
4. Try promoting B under version 1: reject it and keep B1 available in production.

## Hints

- Pass an artifact reference between stages instead of rebuilding.

## Extra challenge

Record which production version each rollback restored.
