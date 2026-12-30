# 46. Timeline Log Explorer

Before you start, you should know how to build a larger web interface and check its speed in browser tools.

## What to build

Group many local events, zoom to a time range, and keep selections stable.

## Sample setup

Use 20,000 made-up events across a day with four event types.

## Build and check

1. Zoom to one hour and show only events from that range, with matching counts.
2. Select one event, then zoom out. Keep it selected or show where it sits in the full day.
3. Search for an event outside the visible range. Offer to jump to it.

## Hints

- Use time buckets so zoomed-out views do not need to draw every event.

## Extra challenge

Compare two ranges with the same scale.
