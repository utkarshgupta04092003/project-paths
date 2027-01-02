# 16. Home Router Simulator

Build a simulator of NAT (network address translation), which lets many home devices share one public address. It shows why replies get in and strangers usually do not.

**Time:** about 10–15 hours

Before you start, you should know IP addresses, ports, TCP, UDP and dictionaries.

## What to build

- Inside addresses are in `10.0.0.0/8`; drop other inside sources as `bad-source`. The public address is `203.0.113.5`.
- Outbound traffic creates or reuses a mapping for (protocol, inside address, port). Its public port is the inside port if free for that protocol, else the next free one above, wrapping 65535 to 1024. Inside ports below 1024 search from 1024.
- Inbound traffic needs a sender address and port that this mapping has sent to. Else drop `filtered`. With no mapping, drop `no-mapping`.
- At most 5 mappings exist. A sixth is dropped as `table-full`.
- A UDP mapping ends after 30 s without outbound traffic, TCP after 300 s, including exactly that long.
- Once both sides have sent TCP `FIN` (finished), the mapping ends 10 s after the second. `RST` (reset) is passed on, then ends it at once.
- A fixed forward sends TCP public port 8080 to `10.0.0.20:80` from any source, and serves that device's outbound traffic too. It does not count toward 5.
- A restart forgets all mappings, not the forward.

## Sample packets

A is `10.0.0.2:5000`, B is `10.0.0.3:5000`, S is `198.51.100.7`, T is `198.51.100.8`. "In" packets go to the public port shown. Run the left column, then the right.

```text
0 udp out A > S:53              12 udp out 10.0.0.6:7000 > S:53
1 udp out B > S:53              30 udp in S:53 > 5000
2 udp in S:53 > 5001            31 udp in S:53 > 5001
3 udp in T:53 > 5000            31 udp out 10.0.0.6:7000 > S:53
4 udp in S:54 > 5000            36 udp in S:53 > 5000
5 tcp out A > S:443             36 udp out B > S:53
6 udp out A > T:53              100 tcp out A > S:443 FIN
7 udp in T:53 > 5000            101 tcp in S:443 > 5000 FIN
8 tcp in S:9999 > 8080          110 tcp in S:443 > 5000
9 udp out 10.0.0.4:80 > S:53    111 tcp in S:443 > 5000
10 tcp out 10.0.0.20:80 > S:9999  112 tcp out 10.0.0.5:6000 > T:443
11 udp out 10.0.0.5:6000 > S:53   113 tcp in T:443 > 6000 RST
                                  114 tcp in T:443 > 6000
```

## Build and check

1. Map ports. A gets public 5000, B 5001. At 2, deliver to B. At 5, TCP also gets 5000. At 6, A reuses UDP 5000.
2. Add filtering and the forward. Times 3 and 4 are `filtered`; 7 reaches A; 8 reaches `10.0.0.20:80`. Public ports at 9, 10 and 11 are 1024, 8080 and 6000. At 12, `table-full`.
3. Add timeouts. At 30, deliver to A. At 31, B's reply is `no-mapping`, then device `.6` gets 7000. At 36, A's reply is `no-mapping`, and B now gets public 5000.
4. Add TCP endings. Times 100, 101 and 110 pass; 111 is `no-mapping`. At 112 the port is 6000; 113 passes; 114 is `no-mapping`. Restart: S:9999 to 8080 still passes, but UDP from S:53 to 5000 is `no-mapping`.

## Hints

- You need one lookup for outbound and another for inbound. Remove from both.
- End old mappings before looking at each packet.

## Extra challenge

Let an inside device reach the forward through the public address (hairpinning), and decide which source the server sees.
