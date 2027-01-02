# 06. Link Quality Meter

Build a tool that sends small test messages and reports how good a connection is. It helps explain why calls break up or games lag.

**Time:** about 10–14 hours

Before you start, you should know averages, percentages, timers and reading data files.

## What to build

**UDP** sends single messages that may be lost, repeated or reordered. A **probe** is a numbered test message that the other side echoes back. Its **RTT** (round-trip time) is reply time minus send time.

- The first reply to a probe counts if RTT ≤ 500 ms. A later first reply is `late`, and the probe is lost. Further replies to a probe are `dup`. A number never sent is `unknown`.
- `reordered` counts accepted replies whose number is lower than an earlier accepted one.
- Report sent, received, loss % and the longest run of lost probes.
- Over received probes report min, average, max and p90. p90 is the value at position `ceil(0.9 × count)` (rounded up) in sorted order.
- **Jitter** is how much RTT changes: the average absolute difference between neighbouring received probes, in probe-number order.
- Print one decimal for loss, average and jitter. Use `-` when there is no value (jitter needs two).
- Verdict: `bad` if loss > 5% or p90 > 200; else `fair` if loss > 1% or jitter > 30; else `good`.

## Sample recording

Probe n (1 to 20) was sent at `(n−1) × 100` ms. Replies as `time:number`, in arrival order:

```text
40:1    150:2   245:3   560:6   740:8
860:7   955:10  1150:12 1250:13 1290:13
1300:9  1370:14 1465:15 1501:11 1600:99
1645:17 1745:18 1880:19 1960:20
```

## Build and check

1. Report 20 sent, 16 received, loss 20.0%, longest run 2. One each of `late`, `dup` and `unknown`, and 2 `reordered`.
2. RTT: min 40, average 94.7, max 500, p90 260, jitter 97.3. Verdict `bad`.
3. Generate 100-probe recordings with every RTT 40 and these changes. Probe 50 lost: `good`. Probes 50 and 60 lost: `fair`. Lose 10, 20, 30, 40, 50: `fair`. Also lose 60: `bad`. With no loss, RTT alternating 40, 70: jitter 30.0, `good`. Alternating 40, 71: `fair`. All 200: `good`. All 201: `bad`. No replies at all: loss 100.0%, `-` values, `bad`.
4. Write an echo responder on `127.0.0.1` and send 100 real probes, 20 ms apart, then wait 500 ms. Responder ignoring every 10th probe: loss 10.0%, longest run 1. Delaying every reply 250 ms: `bad`, and no loss. No responder: loss 100.0%, no crash.

## Hints

- Keep one function that takes send and receive events. Use it for both the recording and live runs.
- Use a clock that never jumps backwards.
- Delayed replies must not delay the next probe or the next reply.
- Some systems report an error on the next UDP read when nobody listens. Handle it.

## Extra challenge

Draw a text chart of RTT over time, marking each lost probe.
