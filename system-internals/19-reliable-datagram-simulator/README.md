# 19. Reliable Datagram Simulator

Build a protocol that delivers messages in order over a simulated network that loses, repeats, delays and damages packets. It shows how TCP-like reliability works.

**Time:** about 15–20 hours

Before you start, you should know queues and byte arrays. No real network is used.

## What to build

- Data packet: `01`, sequence number (1 byte), payload length (1), payload (1–200 bytes), checksum (sum of earlier bytes mod 256). Acknowledgment (ACK): `02`, next expected number, `00`, checksum. Discard damaged packets silently.
- Sequence numbers wrap from 255 to 0. At most W packets (1–127) may be unacknowledged.
- The receiver delivers only the expected number. It answers every undamaged data packet with an ACK of the number it now expects.
- ACK a is new if `(a − base) mod 256` is from 1 to the unacknowledged count; base is the oldest unacknowledged number. Accept it (base becomes a), else ignore it.
- One timer, limit 4 ticks. Sending starts it if stopped. A new ACK restarts it, or stops it if nothing is waiting. On expiry, resend all unacknowledged packets in order and restart. The sixth expiry in a row without a new ACK prints `failed`.
- Time is counted in ticks. A packet sent at tick t arrives at t+1. Each tick: first handle arrivals in the order sent, then check the timer. After each new ACK, fill the window before handling the next arrival. Start by filling it at tick 0.
- Faults name the nth data (`Dn`) or ACK (`An`) transmission, counting from 1: `drop`, `dup` (arrives twice), `corrupt` (XOR last byte with 1), `delay x k` (arrives k ticks late).
- Stop when everything is acknowledged. Print the tick, data and ACK transmissions, and delivered messages.

## Sample runs

Numbers start at 0 unless stated.

| Run | W | Messages | Faults |
| :--- | ---: | ---: | ---: |
| P | 1 | one, two, three | drop D1, drop A2 |
| Q | 1 | x, y | delay A1 5 |
| R | 1 | hi, yo | corrupt D1, dup D2 |
| S | 3 | a, b, c, d, e (start 254) | drop D2 |

## Build and check

1. Encode data 0 `A` as `01 00 01 41 43`, data 254 `a` as `01 FE 01 61 61`, ACK 1 as `02 01 00 03`, ACK 255 as `02 FF 00 01`. With no faults, `x, y` ends at tick 4: 2 data, 2 ACKs.
2. P: resends at ticks 4 and 10; ends at tick 14, 5 data, 4 ACKs. Q: the late ACK at tick 7 is ignored; ends at tick 8, 3 data, 3 ACKs. R: ends at tick 8, 3 data, 3 ACKs, each message delivered once.
3. S: at tick 2 `d` is sent; at tick 6 `b c d` are resent; at tick 8 `e` is sent. Ends at tick 10, 8 data, 7 ACKs. With W=1 instead: tick 14, 6 data, 5 ACKs.
4. One message with `delay A1 2` ends at tick 4 with 1 data: the ACK beats the timer. Dropping every data packet prints `failed` at tick 24 after 6 data transmissions. An empty message list ends at tick 0 with nothing sent.

## Hints

- Make the network a list of (arrival tick, send order, bytes).
- Sender and receiver should share only packets.

## Extra challenge

Add selective repeat: the receiver keeps early packets, and only missing ones are resent.
