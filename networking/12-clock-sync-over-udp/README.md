# 12. Clock Sync over UDP

Build a time server and a client that finds how wrong its clock is, even though messages take time to travel. Machines that share logs need this.

**Time:** about 6–9 hours

Before you start, you should know how to send and receive UDP datagrams (single messages with no delivery promise) and set a receive timeout.

## What to build

- The client sends `REQ seq t1`; the server answers `REP seq t1 t2 t3`. The times, in milliseconds, are client send (`t1`), server receive (`t2`) and server send (`t3`). The client receives at `t4`.
- **Offset** (how far the server is ahead) is `((t2 − t1) + (t3 − t4)) / 2`. **Delay** (travel both ways) is `(t4 − t1) − (t3 − t2)`.
- One probe (request and reply) is open at a time. It is lost without a good reply within 1000 ms. Exactly 1000 ms counts.
- Ignore a reply with the wrong `seq` or `t1`, `t3` before `t2`, or negative delay. Keep waiting.
- The best sample has the smallest delay, then the lowest `seq`.
- If the best offset is at most 128 ms either way, **slew**: correct by 1 ms for every 100 ms that pass. If larger, **step**: jump at once. With no sample, change nothing.
- Tests can replace the clocks and network with simulated ones.

## Sample probes

The client clock shows true time, and the server is 300 ms ahead. Probe `k` is sent at `2000 × k`. Columns are travel time out, server time between `t2` and `t3`, and travel time back.

```text
k    out  work  back
1     20     5    20
2     80     5    20
3     20     5   140
4    request lost
5     10     5    12
6    600     5   500
7      9    50    13
8     30     5    30   reply arrives twice, 1 ms apart
9    500     0   500
10     9     5    11
```

## Build and check

1. Simulate probe 1: `t1=2000, t2=2320, t3=2325, t4=2045`, offset 300, delay 40. Probes 2, 3 and 5 give offsets 330, 240 and 299, with delays 100, 160 and 22.
2. Add timeouts and reply checks. After probes 1–8 the best is probe 5 (offset 299), which ties with 7 at delay 22. After all ten it is probe 10 (offset 299, delay 20). There are 8 samples and 2 lost probes. Two replies are ignored: the late one from 6 and the copy from 8. The mean of the 8 offsets is 295.75.
3. Add correction. The result, 299, steps the clock. With one probe, out and back 10, server leads of 128 and −128 ms slew; 129 and −129 step. With a lead of −128, the client clock advances 990 ms in the next 1000 ms. With 50, it advances 6050 ms in the next 6000. A forged reply with `t2=1000, t3=2000`, arriving 40 ms after sending, is ignored.
4. Run both programs on 127.0.0.1 with real UDP, adding 300 ms to the server's clock reading. Send 8 probes. The best offset is within `delay / 2 + 2` of 300. Stop the server: all 8 are lost and the clock stays unchanged.

## Hints

- Compare offset errors with `(out − back) / 2`. This shows why short delays are trustworthy.
- Time your timeouts with a clock that never jumps.

## Extra challenge

Estimate how fast the client clock drifts (runs fast or slow), and correct for it.
