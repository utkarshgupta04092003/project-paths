# 41. RAG Failure Explorer

Before you start, you should know how to build a model-based workflow and measure its results on a fixed test set.

## What to build

Show whether a wrong answer came from missing source text or a model mistake.

## Sample setup

Use five help articles and cases where the right article is found, missed, or misread.

## Build and check

1. Show the search results and the final answer next to the expected article and facts.
2. Label a missed article as a search failure and a misread article as an answer failure.
3. Ask a question no source covers. Check that a model answer without support is flagged.

## Hints

- Give each failed case a reason and an example that reproduces it.

## Extra challenge

Compare failure counts before and after changing which sections go to the model.
