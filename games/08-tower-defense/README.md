# 08. Tower Defense

Build a strategy game where placed towers stop enemies walking along a road. It lets players try plans and see which one holds.

**Time:** about 18–26 hours

Before you start, you should know how to model several kinds of objects, update them in a fixed order, and handle clicks on a grid.

## What to build

- Start with 100 coins and 5 lives. Build between waves on an empty non-road cell. Reject road cells, occupied cells, or too little money. Selling refunds half.
- A wave tick is 100 milliseconds. Each tick: spawn, move, then shoot. A wave starts at tick 0 with all towers ready.
- An enemy's road index is `floor((tick - spawn) / delay)`. Reaching index 12 removes it and costs one life.
- A tower reaches cells where `dx² + dy² ≤ 4`. It targets the enemy furthest along, then the earliest spawned. Towers fire in build order.
- After firing at tick `t`, a tower is ready at `t + cooldown`. Dead enemies vanish and pay at once.
- Zero lives loses. Surviving all waves wins. A 2× speed button changes real time only, not results.
- Test mode can load any wave, with a **Step** button.

## Sample data

The grid is 10 wide and 5 high. Road indexes 0–11, as `(column,row)`:

```text
(0,1) (1,1) (2,1) (3,1) (3,2) (3,3)
(4,3) (5,3) (6,3) (7,3) (8,3) (9,3)
```

| Tower | Cost | Damage | Cooldown | Hits |
| :--- | ---: | ---: | ---: | ---: |
| Dart | 50 | 10 | 5 | target |
| Blast | 80 | 15 | 10 | all on target's cell |

| Enemy | Health | Delay | Reward |
| :--- | ---: | ---: | ---: |
| Walker | 30 | 5 | 10 |
| Runner | 20 | 2 | 15 |

Wave 1: walkers at ticks 0, 10, 20. Wave 2: runners at 0, 4, 8. Wave T (test only): two walkers at 0.

## Build and check

1. Run wave 1 with no towers. Lives drop at ticks 60, 70, and 80, leaving 2.
2. Restart. Build a Dart at `(2,2)`. Building on it or on `(3,2)` fails. Run wave 1: kills at ticks 15, 30, 45; coins 80, lives 5.
3. Run wave 2. Only the first runner dies, at tick 7. Coins are 95, lives 3.
4. Restart, build the same Dart, and run wave 1. Add a Dart at `(4,2)`, then run wave 2: kills at 6, 11, 16; coins 75, lives 5. Restart, build a Blast at `(2,2)`, and run wave T: both die at tick 15; coins 40. Sell it: coins 80. At 2× speed, repeat check 2 with the same results.

## Hints

- Keep tower and enemy numbers in data, not in drawing code.
- Work out once which road cells each tower can reach.

## Extra challenge

Add a tower that slows enemies, with a clear rule for repeated hits.
