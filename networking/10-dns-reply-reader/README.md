# 10. DNS Reply Reader

Build a tool that reads the binary replies of DNS, the system that turns names into addresses, and rejects damaged or hostile ones.

**Time:** about 12–16 hours

Before you start, you should know hexadecimal, bit operations and UDP sockets.

## What to build

All numbers are big-endian (largest part first). A packet has a 12-byte header: ID, flags, then counts of questions, answers, authority and additional records (2 bytes each). A question is a name, type and class. A record is a name, type, class, TTL (seconds to keep it, 4 bytes), data length (2) and data.

- A name is length-prefixed labels ending in `00`. Two bytes starting with bits `11` are a **pointer**: the other 14 bits are an offset from the packet start.
- A pointer must go to an offset below its own, and a name may follow at most 10. Else `bad pointer`.
- Decode types A (1), CNAME (5), SOA (6: two names, five 4-byte numbers), MX (15: number, name), TXT (16: length-prefixed strings) and AAAA (28: print eight 4-digit groups). Others print `TYPEn` and hex data.
- The response code is the low 4 bits of flags. For code 3, print `negative ttl`: the smaller of the SOA's TTL and its last number.
- Errors print one line only: `truncated`, `bad pointer`, `bad record` (wrong data length) or `trailing bytes`. A packet whose top flag bit is 0 is `not a reply`.

## Sample packets

```text
P1 (43 bytes)
1A 2B 81 80 00 01 00 01 00 00 00 00
04 63 6C 75 62 04 74 65 73 74 00 00 01 00 01
C0 0C 00 01 00 01 00 00 00 3C 00 04 C0 00 02 04

P2 (77)
00 07 81 80 00 01 00 03 00 00 00 00
03 77 77 77 04 63 6C 75 62 04 74 65 73 74 00 00 01 00 01
C0 0C 00 05 00 01 00 00 01 2C 00 02 C0 10
C0 10 00 01 00 01 00 00 00 3C 00 04 C0 00 02 04
C0 10 00 01 00 01 00 00 00 3C 00 04 C0 00 02 05

P3 (97)
00 08 81 80 00 01 00 02 00 00 00 01
04 63 6C 75 62 04 74 65 73 74 00 00 0F 00 01
C0 0C 00 0F 00 01 00 00 0E 10 00 09 00 0A 04 6D 61 69 6C C0 0C
C0 0C 00 10 00 01 00 00 00 3C 00 09 02 68 69 05 74 68 65 72 65
C0 29 00 1C 00 01 00 00 0E 10 00 10
20 01 0D B8 00 00 00 00 00 00 00 00 00 00 00 25

P4 (75)
00 09 81 83 00 01 00 00 00 01 00 00
02 6E 6F 04 63 6C 75 62 04 74 65 73 74 00 00 01 00 01
C0 0F 00 06 00 01 00 00 00 3C 00 21
02 6E 73 C0 0F 05 61 64 6D 69 6E C0 0F
00 00 00 01 00 00 0E 10 00 00 02 58 00 09 3A 80 00 00 00 1E

P5 (20)
00 0A 81 80 00 01 00 00 00 00 00 00 01 61 C0 0C 00 01 00 01
```

## Build and check

1. P1: `club.test A 60 192.0.2.4`. P2: `www.club.test CNAME 300 club.test`, then `club.test` A records `.4` and `.5`.
2. P3: `club.test MX 3600 10 mail.club.test`, `club.test TXT 60 "hi" "there"`, and additional `mail.club.test AAAA 3600 2001:0db8:0000:0000:0000:0000:0000:0025`. P4: code 3, `club.test SOA 60 ns.club.test admin.club.test 1 3600 600 604800 30`, `negative ttl=30`.
3. P5: `bad pointer`. Change P1 (offsets start at 0): keep 40 bytes, or set byte 7 to `02`: `truncated`. Put `C0 1B` or `C0 1D` at offset 27: `bad pointer`. Byte 38 = `03`: `bad record`. Append `00`: `trailing bytes`. Byte 30 = `63`: `TYPE99` with `C0 00 02 04`.
4. Build the query for `club.test` A, ID `1A2B`, flags `01 00`: 27 bytes. Send it to your fake server on `127.0.0.1`. The server replies with P1 using ID `1A2C`, then P1: accept only the second (ID and question must match). With a silent server, send twice, 2 seconds apart, then print `timeout`.

## Hints

- After a pointer, continue after its two bytes, not at its target.

## Extra challenge

Also build replies, compressing repeated names.
