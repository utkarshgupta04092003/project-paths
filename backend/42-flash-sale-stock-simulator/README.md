# 42. Flash Sale Stock Simulator

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Reserve stock under load and release holds that expire.

## Sample setup

Start with 10 shirts and allow each test buyer to hold one for five minutes.

## Build and check

1. Send 20 reserve requests at once. Check that at most 10 succeed.
2. Confirm two holds and let the other holds expire. Check which shirts can be bought again.
3. Send a checkout just as a hold expires. Apply a clear rule and never sell the same stock twice.

## Hints

- Make reserve, confirm, and release changes in shared storage.

## Extra challenge

Compare throughput with several workers and show how you check for overselling.
