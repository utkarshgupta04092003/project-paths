# 24. Feature Rollout Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Keep users in stable rollout groups and record flag changes.

## Sample setup

Use 100 fixed demo user IDs and one New layout flag at 20 percent.

## Build and check

1. Evaluate all IDs in two runs. The same users should get the flag each time.
2. Raise the rollout to 40 percent and check that everyone in the earlier group stays in it.
3. Turn the flag off and check that no demo user gets it. Record the change with its time.

## Hints

- Map each ID and flag to a stable group before comparing the percentage.

## Extra challenge

Add a fixed test-user override and show it in the audit history.
