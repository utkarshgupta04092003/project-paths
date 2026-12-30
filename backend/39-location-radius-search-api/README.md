# 39. Location Radius Search API

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Find nearby points and compare search speed across many records.

## Sample setup

Use a park map measured in meters. Put A at (0, 0), B at (3, 4), and C at (6, 0).

## Build and check

1. Search within 5 meters of A. Include A and B but leave out C.
2. Add many points and compare a basic search with a spatial index or grid.
3. Ask for a negative radius. Return an error instead of searching.

## Hints

- Keep units explicit and treat the radius edge consistently.

## Extra challenge

Add a filter for the kind of place.
