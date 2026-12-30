# 54. 3D Terrain Explorer

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Load terrain in pieces and change its detail as users zoom.

## Sample setup

Use a made-up terrain split into nine tiles at two detail levels.

## Build and check

1. Open the full map with low-detail tiles and move the view to the center tile.
2. Zoom in and load high detail only in or near the view.
3. Drop one detailed tile request. Keep the low-detail tile visible and allow retry.

## Hints

- Keep tile coordinates separate from their display detail.

## Extra challenge

Add a trail overlay that stays aligned when detail changes.
