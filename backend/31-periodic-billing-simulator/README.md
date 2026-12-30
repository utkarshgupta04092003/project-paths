# 31. Periodic Billing Simulator

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Run subscription periods against fake data and prevent duplicate invoices.

## Sample setup

Use a fake monthly plan of 100 points and one demo subscriber. Use a clock you can move.

## Build and check

1. Run the scheduler at the end of the first period and create one simulated invoice.
2. Run the same period again and check that it returns or reuses the same invoice.
3. Pause the account before the next period. Check that the next simulated bill follows your written pause rule.

## Hints

- Use the subscriber ID and period as a unique invoice key.

## Extra challenge

Show how a plan change takes effect on a later period.
