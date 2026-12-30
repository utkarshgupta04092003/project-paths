# 32. Multi-Tenant Settings Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Manage separate settings for several teams and track changes.

## Sample setup

Use Team A and Team B with different time zones and a shared setting name called Display mode.

## Build and check

1. Read each team's settings using its own demo account.
2. Update Display mode for Team A and verify that Team B keeps its old value.
3. Check that an account outside Team B cannot read its settings through your normal permission checks.

## Hints

- Keep the team ID with each setting and check it on the server.

## Extra challenge

Let an admin restore a team's settings from an earlier revision.
