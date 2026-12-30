# 12. API Usage Meter

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Count requests by account and reset usage at the right time.

## Sample setup

Use two accounts and a limit of three requests per day in UTC.

## Build and check

1. Send three requests for the first account and show the remaining count after each.
2. Send a fourth and check that it is rejected while the second account still has three requests left.
3. Advance to the next UTC day and check that the first account gets a fresh allowance.

## Hints

- Define whether failed requests count and use the same rule everywhere.

## Extra challenge

Offer a separate hourly limit alongside the daily limit.
