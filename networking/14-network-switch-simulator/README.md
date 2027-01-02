# 14. Network Switch Simulator

Build a simulator of a network switch and its computers. It shows why a frame (a local network message) reaches one computer or all of them.

**Time:** about 9–13 hours

Before you start, you should know what MAC addresses (network card IDs) and IP addresses are, and how to process timed events.

## What to build

- The switch has ports 1–5, all up at first. On each frame it first removes table entries not refreshed for 300 s or more, then learns source MAC → arrival port.
- The table holds 4 entries. When full, a new MAC is not learned. Known MACs are still updated, including a new port.
- Broadcast (to everyone) and unknown destinations are **flooded**: sent to every up port except the arrival port. A known destination on another port gets the frame there only. If it is on the arrival port, drop it.
- `down P` removes all entries for port P and stops traffic there.
- A host (computer) accepts only frames for its MAC or broadcast.
- Hosts find MACs with ARP: broadcast "who has this IP?", and the owner replies directly. Owner and asker save each other's address for good.
- `send X Y` sends one data frame from X to Y's IP, doing ARP first if needed. With no reply, print `unreachable`.

## Sample network

A and B share port 1 through a hub (a box that copies frames to all its devices). C is on port 2, D on 3, and E joins port 4 at time 40. A to E have IPs `10.0.0.1` to `.5`. F, `10.0.0.6`, does not exist. Use letters as MACs.

```text
0 send A C       51 send C D           320 send A B
10 send C A      60 plug D into 5      321 send A E
20 send B A      60 send D C           330 send E A
30 send C D      61 send C D           331 send A E
40 send E A                            340 send A F
50 down 3
```

Run the left column, then the middle, then the right.

## Build and check

1. Learn and forward. At time 0 there are three frames: flood 2,3,4,5; forward to 1; forward to 2. At 10, forward to 1. The table is A:1, C:2.
2. Add ARP, filtering and the size limit. At 20: flood 2,3,4,5, then reply and data are dropped. At 30: flood 1,3,4,5; forward 2; forward 3. At 40: flood 1,2,3,5; A's reply is flooded to 2,3,4,5; data goes to 1. E is not in the full table.
3. Add link changes. At 51, C's data is flooded to 1,4,5 and D misses it. At 60, D's data goes to 2 without new ARP. At 61, forward to 5. The table is A:1, B:1, C:2, D:5.
4. Add aging. At 320, B is exactly 300 s old, so A's data is flooded to 2,4,5. At 321, data for E is flooded the same way. At 330, E is learned and data goes to 1. At 331, forward to 4. At 340, the ARP request is flooded to 2,4,5 and A prints `unreachable`. The final table is A:1, C:2, D:5, E:4.

## Hints

- The switch reads only MACs, never IPs.
- Put frames in one queue and handle them in order.

## Extra challenge

Connect two switches with two cables and watch a broadcast loop. Add a hop limit to stop your simulation.
