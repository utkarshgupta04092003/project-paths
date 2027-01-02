# 11. Capture File Reader

Build a tool that reads a packet capture (a saved record of network traffic) and summarises who talked to whom. It helps with debugging network programs.

**Time:** about 12–16 hours

Before you start, you should know hexadecimal, byte order and IPv4 addresses. Use only the file below. Never capture live traffic.

## What to build

The file has a 24-byte header (fields of 4, 2, 2, 4, 4, 4 and 4 bytes), then records. Each record has four 4-byte numbers (seconds, microseconds, saved length, original length), then the saved bytes.

- Starting bytes `D4 C3 B2 A1` mean file numbers are little-endian (smallest part first); `A1 B2 C3 D4` mean big-endian. Otherwise: `not a capture file`. Packet bytes are always big-endian.
- A frame starts with destination and source hardware addresses (6 bytes each) and a 2-byte type: `0800` IPv4, `0806` ARP. Others print `other XXXX`.
- Saved length below original: `short`.
- The low half of the first IPv4 byte is the header length in 4-byte units. Bytes 2–3 are total length, byte 9 protocol (6 TCP, 17 UDP), then checksum at 10–11 and addresses at 12–19. Ignore frame bytes beyond total length.
- A header is good if its 16-bit words, added with each carry added back, give `FFFF`. Otherwise `bad checksum`.
- TCP and UDP start with source and destination ports, 2 bytes each. TCP then has the sequence number (bytes 4–7), header length (high half of byte 12, times 4) and flags (byte 13: FIN 01, SYN 02, RST 04, PSH 08, ACK 10). The UDP header is 8 bytes. Payload is what total length leaves after both headers. Ignore TCP and UDP checksums.
- In an ARP body, bytes 14–17 are the sender's IPv4 address and 24–27 the address asked for.
- Print number, seconds since record 1 (six decimals), and details. Then list conversations of good TCP and UDP records, both directions together, with packet and payload-byte totals.
- A file ending inside a record prints `truncated record` after the earlier lines.

## Sample capture

625 bytes. Each block is one record; the first is the file header. Lines starting `#` are not data.

```text
D4 C3 B2 A1 02 00 04 00 00 00 00 00 00 00 00 00 FF FF 00 00 01 00 00 00
# 1
00 F1 53 65 00 00 00 00 2C 00 00 00 2C 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00
45 00 00 1E 00 01 40 00 40 11 26 98 0A 00 00 02 0A 00 00 35
9C 40 00 35 00 0A 00 00 68 69
# 2
00 F1 53 65 DC 05 00 00 2D 00 00 00 2D 00 00 00
02 00 00 00 00 01 02 00 00 00 00 02 08 00
45 00 00 1F 00 02 40 00 40 11 26 96 0A 00 00 35 0A 00 00 02
00 35 9C 40 00 0B 00 00 6F 6B 21
# 3
00 F1 53 65 A0 BB 0D 00 36 00 00 00 36 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00
45 00 00 28 00 03 40 00 40 06 6E C1 0A 00 00 02 C0 00 02 0A
C3 50 00 50 00 00 03 E8 00 00 00 00 50 02 FF FF 00 00 00 00
# 4
01 F1 53 65 A0 86 01 00 36 00 00 00 36 00 00 00
02 00 00 00 00 01 02 00 00 00 00 02 08 00
45 00 00 28 00 04 40 00 40 06 6E C0 C0 00 02 0A 0A 00 00 02
00 50 C3 50 00 00 07 D0 00 00 03 E9 50 12 FF FF 00 00 00 00
# 5
01 F1 53 65 68 87 01 00 3C 00 00 00 3C 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00
45 00 00 28 00 05 40 00 40 06 6E BF 0A 00 00 02 C0 00 02 0A
C3 50 00 50 00 00 03 E9 00 00 07 D1 50 10 FF FF 00 00 00 00
00 00 00 00 00 00
# 6
01 F1 53 65 40 0D 03 00 2A 00 00 00 2A 00 00 00
FF FF FF FF FF FF 02 00 00 00 00 01 08 06
00 01 08 00 06 04 00 01 02 00 00 00 00 01 0A 00 00 02
00 00 00 00 00 00 0A 00 00 01
# 7
01 F1 53 65 E0 93 04 00 2B 00 00 00 2B 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00
45 00 00 1D 00 06 40 00 40 11 26 95 0A 00 00 02 0A 00 00 35
9C 41 00 35 00 09 00 00 78
# 8
02 F1 53 65 00 00 00 00 3D 00 00 00 3D 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00
46 00 00 2F 00 07 40 00 40 06 6B B5 0A 00 00 02 C0 00 02 0A 01 01 01 00
C3 50 00 50 00 00 03 E9 00 00 07 D1 50 18 FF FF 00 00 00 00 47 45 54
# 9
02 F1 53 65 01 00 00 00 14 00 00 00 3C 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 08 00 45 00 00 28 00 08
# 10
02 F1 53 65 20 A1 07 00 12 00 00 00 12 00 00 00
02 00 00 00 00 02 02 00 00 00 00 01 86 DD 60 00 00 00
```

## Build and check

1. Times: `0.000000, 0.001500, 0.900000, 1.100000, 1.100200, 1.200000, 1.300000, 2.000000, 2.000001, 2.500000`.
2. Records 1 and 2: UDP `10.0.0.2:40000` to `10.0.0.53:53` and back, 2 and 3 payload bytes. 6: ARP asks for `10.0.0.1`, from `10.0.0.2`. 7: `bad checksum`. 9: `short`. 10: `other 86DD`.
3. TCP `10.0.0.2:50000` and `192.0.2.10:80`: 3 is `SYN seq=1000`, 4 `SYN,ACK seq=2000`, 5 `ACK seq=1001` with 0 payload, 8 `PSH,ACK` with 3.
4. Conversations: UDP 2 packets, 5 bytes; TCP 4 packets, 3 bytes. A big-endian copy (swap each header field, not packet bytes) prints the same. Cut the file to 624 bytes: nine lines, then `truncated record`.

## Hints

- Find each header's length before reading what follows.

## Extra challenge

Join TCP payloads in sequence order into one file per direction.
