# 17. Checkout Funnel Report

Build a report showing where shoppers give up on the way from looking at a product to buying it. It helps a shop team decide which step to fix first.

**Time:** about 10–14 hours

Before you start, you should know grouped queries, self-joins (joining a table to itself) or window functions, and percentages.

## What to build

- A funnel is a set of steps in order: `view`, `cart`, `checkout`, `purchase`.
- A session (one shopping visit) reaches a step only if it did every earlier step first, in increasing `seq` (event order). Other events between them are fine.
- Every step must happen at most 30 minutes after the `view` that starts the chain. Exactly 30 counts. Try every view as a start and keep the furthest step reached.
- Count each session once per step.
- Report by device and for all devices. Show every known device, even with no sessions.
- Show each step rate (sessions at a step ÷ sessions at the step before) and the overall rate (purchase ÷ view), as percentages with one decimal, halves up. Show `no data` when dividing by 0.
- Name the weakest step: the lowest step rate. On a tie, take the earlier step.
- Ignore events whose session is unknown, and report how many.

## Sample data

Files: [devices.csv](devices.csv) (phone, desktop, tablet), [sessions.csv](sessions.csv), [events.csv](events.csv). `minute` counts from the start of the session.

Below, each event is written as `event@minute`, in `seq` order. In the file each is one row.

| Session | Device | Events |
| :--- | ---: | :--- |
| S01 | phone | view@0, cart@2, checkout@5, purchase@7 |
| S02 | phone | purchase@0, view@1, cart@3 |
| S03 | phone | view@0, view@4, cart@6, cart@7, checkout@9 |
| S04 | phone | view@0, cart@35 |
| S05 | phone | view@0, view@20, cart@40, checkout@45, purchase@50 |
| S06 | desktop | view@0, checkout@2, purchase@3 |
| S07 | desktop | cart@0, view@1, cart@2, checkout@3, purchase@4 |
| S08 | desktop | view@0, cart@5, purchase@8, checkout@9 |
| S09 | desktop | cart@0, checkout@1, purchase@2 |
| S10 | desktop | view@0, cart@10, checkout@20, purchase@31 |
| S11 | desktop | view@0 |
| S12 | phone | (none) |
| S99 | (unknown) | view@0 |

## Build and check

1. Load the files. Expect 12 sessions and 40 events, 1 of them ignored.
2. Find the furthest step per session: S05 reaches purchase (from its second view), S04 only view, S08 checkout, S09 nothing.
3. Report:

| Device | View | Cart | Checkout | Purchase | Overall | Weakest step |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| phone | 5 | 4 | 3 | 2 | 40.0 | checkout to purchase (66.7) |
| desktop | 5 | 3 | 3 | 1 | 20.0 | checkout to purchase (33.3) |
| tablet | 0 | 0 | 0 | 0 | no data | no data |
| all | 10 | 7 | 6 | 3 | 30.0 | checkout to purchase (50.0) |

4. Set the limit to 31 minutes. S10 now purchases. Desktop has 2 purchases, overall 40.0, and its weakest step is view to cart (60.0). All devices: 4 purchases, overall 40.0, weakest checkout to purchase (66.7).

## Hints

- The first `cart` in a session may come before any `view`. Look for the next step after the previous one.
- Work out one "furthest step" number per session, then count.

## Extra challenge

For sessions that stopped, list what they did after their last funnel step.
