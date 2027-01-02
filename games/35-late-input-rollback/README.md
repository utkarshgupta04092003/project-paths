# 35. Late Input Rollback

Build a two-player duel that stays responsive when the other player's input arrives late. It guesses, then rewinds and corrects itself, as many online action games do.

**Time:** about 20–28 hours

Before you start, you should know game loops, copying game state, deterministic rules (same inputs, same result) and message queues.

## What to build

- Two players stand on cells 0–12 with 3 health. Each tick, each gives one input: L, R, W (wait) or Z (zap).
- Order in a tick: both move, staying on the board and possibly sharing a cell. Then zaps happen together: one hits if players are at most 2 cells apart, removing 1 health. A player who zapped cannot zap in the next 2 ticks. Then a player alone on a coin takes it; if both are there, neither does. Health 0 ends the match after the tick.
- A is local. B's inputs arrive as packets marked with a tick number. Without one, predict B's latest known input from an earlier tick, or W.
- Keep a snapshot (full copy of state) after every tick, including cooldowns and coins.
- Before a tick, read all waiting packets. If a past tick used a wrong input, restore the state before the earliest wrong tick and replay to the present. Ignore duplicates.
- Do not run tick `t` while any B input for tick `t − 5` or earlier is missing.
- Simulate delay, reordering and repeats between two views in one program. Show predicted ticks, replay count and both states.

## Sample match

A starts at 2, B at 10. Coins are at 5, 6, 7, 9.

| Tick | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | R | R | R | R | Z | W | L | W |
| B | L | L | L | W | Z | R | R | W |

B's packets for ticks 1–3 arrive before their ticks. Before tick 7, packets arrive as 6, 4, 5, 4. Packet 7 arrives before tick 8, and packet 8 after tick 8.

## Build and check

Write states as position, health, coins.

1. With all inputs on time, after tick 6: A `6,2,2` and B `8,2,2`. After tick 8: A `5,2,2`, B `9,2,2`.
2. Use late packets and stop after tick 6: A `6,3,2`, B `4,2,2`. Coin 6 was not taken on tick 4, but on tick 5.
3. Before tick 7, replay exactly ticks 4–6 and match step 1. Packet 7 causes no replay. After tick 8, B is predicted at 10; packet 8 replays one tick and gives 9.
4. Hold packet 4 back but deliver all others on time: ticks 4–8 run and tick 9 waits. Release it: the state matches the on-time run.

## Hints

- Make one pure step function: state and two inputs produce a new state.
- Store both the input you used and the real input, per tick.

## Extra challenge

Connect two separate processes on your own computer and compare state checksums every tick.
