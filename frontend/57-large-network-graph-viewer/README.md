# 57. Large Network Graph Viewer

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Group related nodes and keep zoom and selection responsive.

## Sample setup

Generate a network with 10,000 nodes and known groups. Label one bridge node Link A.

## Build and check

1. Show group summaries at first and expand them on zoom.
2. Search for Link A, select it, and show its neighbors without moving unrelated groups.
3. Hide one group and confirm its edges no longer accept clicks.

## Hints

- Use a simple view for distant nodes and show detail near the selection.

## Extra challenge

Run layout work outside the main page thread and compare response times.
