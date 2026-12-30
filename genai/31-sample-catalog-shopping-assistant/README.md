# 31. Sample Catalog Shopping Assistant

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Use approved catalog filters and explain which items match a request.

## Sample setup

Use a fictional catalog with three bags. One is blue, costs 30 points, and has a laptop pocket.

## Build and check

1. Ask for a blue bag under 40 points with a laptop pocket. Show only matches from the catalog.
2. Raise the minimum size in a follow-up. Check that the app runs the new filters and can report no matches.
3. Ask the assistant to buy a bag. Explain that this tool only looks up items.

## Hints

- Let the app apply price and stock rules and let the model explain the matches.

## Extra challenge

Show how each suggestion meets the chosen filters.
