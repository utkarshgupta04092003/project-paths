# 22. Tiny VPN-Style Tunnel

Build two programs that carry made-up network packets inside UDP messages, splitting large ones. It shows the inner workings of a tunnel. It is **not encrypted**, its packets can be read or forged, and it is not for real use.

**Time:** about 13–19 hours

Before you start, you should know UDP sockets, binary data with big-endian numbers (largest byte first) and IP address ranges.

## What to build

- An inner packet is 4 bytes source address, 4 bytes destination, then data: 8–1000 bytes in all. Endpoint A sends only to `10.2.0.0/16` (`no-route` otherwise). Longer packets are `too-big`.
- A datagram is at most 100 bytes: `54 55`, version `01`, type (`01` data, `02` keep-alive, `03` reply), then 2 bytes each for packet ID, offset and total length, then up to 90 bytes. IDs count sent packets from 1.
- The receiver B joins fragments (pieces) in any order and ignores duplicates, also for the last 64 finished IDs. Overlaps with different bytes, or a different total, discard the packet.
- Discard an unfinished packet 5 s after its first fragment arrives (at exactly 5 s). Hold at most 4; a fifth removes the oldest.
- Drop bad headers, data past the total, and senders other than the set peer address and port. Deliver only sources in `10.1.0.0/16` with destinations in `10.2.0.0/16`.
- After sending nothing for 10 s, send a keep-alive; answer each one with a reply. After receiving nothing valid for 30 s, show `DOWN`; any valid datagram shows `UP`.

Keep-alives have ID, offset and total 0 and no data.

## Sample packets

Data byte `j` is `j mod 256`. Use source `10.1.0.5` and destination `10.2.0.9` unless shown.

| Packet | Data bytes | Note |
| :--- | ---: | ---: |
| P1 | 12 | |
| P2 | 82 | |
| P3 | 83 | |
| P4 | 172 | |
| P5 | 992 | |
| P6 | 993 | |
| P7 | 4 | destination `192.0.2.1` |

## Build and check

1. Split and send. P1–P5 make 1, 1, 2, 2 and 12 datagrams: 18 datagrams and 1561 bytes. P6 is `too-big`, P7 `no-route`. P3's second datagram is `54 55 01 01 00 03 00 5a 00 5b 52`.
2. Rebuild. B delivers five packets identical to P1–P5. Feeding all datagrams in reverse, each twice, to a fresh B still delivers five.
3. Break things, using a test clock. Withhold P5's seventh datagram: it is pending at 4999 ms and gone at 5000. Send ID 9, total 180, offset 0 with 90 bytes `aa`, then offset 50 with 90 bytes `bb`: discarded. A datagram from another port is ignored. A correct tunnel datagram with inner source `10.3.0.1` is not delivered.
4. Run A alone with a scripted peer, starting `UP` at 0. It sends keep-alives at 10, 20 and 30, and is `DOWN` at 30. A reply at 35 makes it `UP`. It sends a keep-alive at 40 and P1 at 44, then keep-alives at 54 and 64. It is `DOWN` at 65. Finally, run A and B on loopback and repeat step 2's first check.

## Hints

- Track which byte positions have arrived, not just how many bytes.
- Let the clock and socket be replaceable.

## Extra challenge

Add a small status page showing link state, packet counts and drop reasons.
