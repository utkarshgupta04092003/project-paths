# 48. Progressive Image Viewer

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Show a quick preview, load detail as needed, and handle slow connections.

## Sample setup

Use one large image and versions at low, medium, and full detail.

## Build and check

1. Show the low-detail copy first under a slow connection, then replace it when more detail arrives.
2. Zoom into one region and load the detail needed for that view.
3. Make the detailed image fail. Keep the preview on screen and offer a retry.

## Hints

- Keep the image position stable while swapping versions.

## Extra challenge

Cancel detail requests for regions that are no longer visible.
