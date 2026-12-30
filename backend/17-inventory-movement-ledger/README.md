# 17. Inventory Movement Ledger

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Track stock movements and calculate current stock from the record.

## Sample setup

Start with 10 notebooks. Add 6 and take out 4.

## Build and check

1. Save each movement and show a current total of 12.
2. Record a correction of minus 2 without editing older movements. Check the total is 10.
3. Ask to remove 11. Reject the move and keep the total at 10.

## Hints

- Record movements in order and update balances only after validation.

## Extra challenge

Rebuild every balance from its stored movements and compare with the live view.
