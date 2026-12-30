# 46. Knowledge Base Freshness Monitor

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Find answers that use outdated pages after a new document version appears.

## Sample setup

Use a sample parking FAQ with revision 1 saying 8 a.m. and revision 2 saying 9 a.m.

## Build and check

1. Index revision 1 and answer the opening question with a revision label.
2. Publish revision 2. Find the old stored answer, mark it stale, and create a new answer citing 9 a.m.
3. Remove the replacement page. Show that the answer now needs review.

## Hints

- Record the source revision behind every saved answer.

## Extra challenge

Measure how long updates take to reach the answer view.
