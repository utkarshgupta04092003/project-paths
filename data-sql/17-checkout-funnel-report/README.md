# 17. Checkout Funnel Report

Measure progression through a local sample of shopping sessions.

**Time:** about 10–14 hours

Before you start, you should know grouped aggregates and timestamps.

## What to build

- Require view before cart before purchase in one session, using increasing event position.
- Count each session once per stage.
- Group by device.
- Display zero counts for known devices.

## Sample fixture

Session device and ordered events: A phone view/cart/buy; B phone buy/view/cart; C desktop view/buy; D desktop cart/view/cart/buy; E desktop view/view. Known devices also include tablet.

Download the starter data from [sessions.csv](sessions.csv), [events.csv](events.csv).

## Build and check

1. Count viewed sessions: phone 2, desktop 3, tablet 0.
2. Count valid cart sessions: phone 2, desktop 1, tablet 0.
3. Count completed sessions: phone 1, desktop 1, tablet 0.
4. Show phone view-to-buy rate 50%, desktop 33.3% rounded to one decimal, tablet undefined.

## Hints

- Look for each next valid position after the preceding stage.

## Extra challenge

Add a maximum allowed event gap between stages.
