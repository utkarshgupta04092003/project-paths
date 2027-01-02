# 20. Congestion Window Simulator

Build a simulator that shows how TCP senders choose their sending speed, and how two of them come to share one link. It draws the numbers that are normally hidden inside the operating system.

**Time:** about 7–11 hours

Before you start, you should know loops, integer division and that a network link can carry only a limited amount of data at a time.

## What to build

- Each flow (one sender) has a window `cwnd`, the packets it sends in one round trip, and a threshold `ssthresh`.
- The link takes `L` packets per round. If the windows of all flows add up to more than `L`, every flow sees a loss in that round.
- With no loss, below the threshold the window doubles, but not past the threshold (**slow start**). Otherwise it grows by 1 (**congestion avoidance**).
- After a loss, set `ssthresh` to half the window, rounded down, at least 2, and set `cwnd` to it.
- A scripted **timeout** (no answer at all) sets `ssthresh` the same way but `cwnd` to 1. It wins over an ordinary loss, and that flow delivers nothing that round.
- Delivered packets equal `cwnd` with no loss. In an overflow they are `floor(cwnd × L / total windows)`.
- Reject `L` below 1, `cwnd` below 1 or `ssthresh` below 2.
- Output one row per round and flow, and draw the windows as a text or image chart.

## Sample scenarios

| Scenario | L | Flow: cwnd, ssthresh | Rounds | Timeout |
| :--- | ---: | ---: | ---: | ---: |
| solo | 20 | X: 1, 16 | 20 | round 14 |
| pair | 20 | X: 15, 2 and Y: 1, 2 | 24 | none |

## Build and check

1. Run rounds 1–9 of `solo`. The windows sent are 1, 2, 4, 8, 16, 17, 18, 19, 20. A total of exactly 20 is not a loss.
2. Add loss and timeout. Rounds 10–20 send 21, 10, 11, 12, 13, 1, 2, 4, 6, 7, 8. Round 10 is a loss and round 14 a timeout.
3. Count packets. Over 20 rounds `solo` sends 200, delivers 186 and loses 14. It uses 46.5% of the 400 packets the link could carry.
4. Run `pair`. Losses happen in rounds 4, 10, 17 and 24, where X and Y send (18, 4), (14, 7), (13, 9) and (12, 10). Compute the fairness score `(x + y)² / (2 × (x² + y²))`, where 1 means equal shares. It is 0.712 in round 4 and 0.992 in round 24, to three decimals.

## Hints

- Record what was sent before you update the window.
- Decide about overflow from all flows before changing any of them.
- Look at the gap between X and Y at each loss. Which rule shrinks it?

## Extra challenge

Change the loss rule to "subtract 5, at least 1" and compare the gap between the flows over 100 rounds.
