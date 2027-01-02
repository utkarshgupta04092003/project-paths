# 22. Ring Buffer

Build a recorder that keeps the latest log messages in a fixed block of bytes. Devices and servers use this to remember what happened just before a fault.

**Time:** about 5–8 hours

Before you start, you should know arrays, the remainder (`mod`) operation and writing a small class.

## What to build

- A ring (an array whose end joins back to its start) of C bytes, C from 4 to 65536 (`bad size` otherwise). Keep `head` (position of the oldest record) and `used` (bytes in use). `tail`, where the next write starts, is `(head + used) mod C`.
- A record is one length byte, then the text: 1–9 lowercase letters (`bad text` otherwise). It may continue past the end to position 0.
- `push TEXT` prints `ok`. If the record is larger than C, print `too big` and change nothing. If there is not enough free space, mode `reject` prints `full`; mode `drop` removes oldest records until it fits and prints `ok dropped N`.
- `pop` removes and prints the oldest text, or prints `empty`. Removing never erases bytes or moves `head` back to 0.
- `list` prints texts from oldest to newest. `stats` prints `head=H tail=T used=U records=R`.
- `dump` prints all C positions: letters as they are, a length byte as its digit, a never-written position as `.`.
- `resize N` makes a new array of `.` and copies the records to it from position 0, so `head` is 0. If they need more than N bytes, `reject` prints `full` and changes nothing; `drop` removes oldest first and prints `ok dropped N`.
- Do not move stored bytes on `push` or `pop`, and do not use a ready-made queue.

## Sample commands

C is 16 and the mode is `drop`.

```text
push cat
push horse
push ox
pop
push zebra
push emu
push pelican
pop
pop
pop
push yak
```

## Build and check

1. Run lines 1–5. `pop` prints `cat`. `dump` is `brat5horse2ox5ze`, and `stats` is `head=4 tail=3 used=15 records=3`.
2. Run lines 6–7. They print `ok dropped 1` (dump `bra3emurse2ox5ze`) and `ok dropped 2` (dump `bra3emu7pelicane`, `head=3 tail=15 used=12 records=2`). Lines 8–10 print `emu`, `pelican`, `empty`. After line 11, `dump` is `yak3emu7pelican3` and `stats` is `head=15 tail=3 used=4 records=1`.
3. Start again in `reject` mode. Push `cat`, `horse`, `ox`, `me`: `dump` is `3cat5horse2ox2me` and `stats` is `head=0 tail=0 used=16 records=4`. `push a` prints `full`. `pop`, then `push a` prints `ok`.
4. In `drop` mode, run lines 1–7, then `resize 12`: dump `3emu7pelican`. `resize 8` prints `ok dropped 1`, dump `7pelican`. `push elephant` is `too big`. `push a` drops 1 and dumps `1aelican`. Then, with C = 1000, use a script to push for i from 1 to 10000 a text of `x` repeated `(i mod 9) + 1` times. `stats` is `head=1 tail=997 used=996 records=166`, and the first `pop` prints `xxxxxxxx`.

## Hints

- When `head` equals `tail`, the ring may be empty or full. Which value tells you?
- Write one function that reads the byte `k` places after `head`.

## Extra challenge

Add a second reader with its own position. Decide what it sees when records it has not read are dropped.
