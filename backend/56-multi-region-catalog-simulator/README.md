# 56. Multi-Region Catalog Simulator

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Track changes across regions and show how conflicting edits settle.

## Sample setup

Use East and West demo regions with a product named Blue cup.

## Build and check

1. Change its stock label in East and show it in West after updates are delivered.
2. Pause sync and rename it differently in each region. Resume and apply the same conflict rule in both.
3. Deliver an older change again and check that it does not undo the settled value.

## Hints

- Keep enough change history to explain which edit won.

## Extra challenge

Allow selected fields to merge even when names conflict.
