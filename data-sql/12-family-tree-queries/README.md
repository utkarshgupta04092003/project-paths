# 12. Family Tree Queries

Answer ancestor and distance questions for a fictional family.

**Time:** about 7–11 hours

Before you start, you should know joins and common table expressions.

## What to build

- Store parent-to-child edges.
- Traverse upward from a selected person.
- Show one row per ancestor at minimum distance.
- Detect revisits on the current path and stop that path.

## Sample fixture

Edges: Ada→Bo, Ada→Cy, Bo→Dee, Cy→Dee, Dee→Eli. Fay is known with no edges. Use a separate invalid fixture with Eli→Ada added.

Download the starter data from [people.csv](people.csv), [parent_edges.csv](parent_edges.csv).

## Build and check

1. Query Eli: Dee at 1, Bo and Cy at 2, Ada at 3.
2. Query Ada: return zero ancestors.
3. Query Fay: return a valid empty result; query Zed: report an unknown person.
4. Run the cycle fixture from Eli: report a cycle and emit no ancestor row for Eli.

## Hints

- Carry a path separately from the final set of grouped results.

## Extra challenge

Find the nearest shared ancestor for two people.
