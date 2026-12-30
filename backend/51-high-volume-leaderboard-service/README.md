# 51. High-Volume Leaderboard Service

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Handle frequent score updates and return rankings with stable ties.

## Sample setup

Use 1,000 players and update two players to the same score.

## Build and check

1. Return the top ten and use a stable tie rule. Check that repeated reads give the same order.
2. Send score updates from multiple workers. Confirm that each accepted update appears in the rankings.
3. Re-send one recorded update. Keep the same score and rank.

## Hints

- Define whether updates add points or replace a score before building the ranking.

## Extra challenge

Add a separate weekly board and check its reset.
