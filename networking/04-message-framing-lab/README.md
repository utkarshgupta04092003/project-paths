# 04. Message Framing Lab

Build two decoders that cut a stream of bytes back into messages. Every program that sends messages over TCP needs one.

**Time:** about 7–10 hours

Before you start, you should know byte arrays, hexadecimal (base 16) and basic TCP sockets.

## What to build

TCP delivers bytes in order, but not message by message. One read may hold half a message or three. **Framing** is the rule that marks where each message ends. Each decoder accepts chunks of any size, and its output must not depend on the chunk sizes. Print payloads as hex, or `-` if empty.

**Length framing.** A frame is a type (1 byte), a length (2 bytes, larger part first), then that many payload bytes.

- Type `01` prints `text HEX`. Type `02` prints `ping`, but with a payload prints `bad ping`. Type `03` prints `end`.
- Any other type prints `skip type=XX` and decoding continues.
- A length over 300 prints `too big` and stops: the stream cannot be trusted.
- Any byte after `end` prints `after end` once, and stops.

**Line framing.** A message ends at byte `0A`. Inside it, `5C 6E` means `0A`, and `5C 5C` means `5C`.

- A good message prints `text HEX`.
- Any other byte after `5C`, including `0A`, gives `bad escape`. Drop that message up to its `0A`.
- A decoded message over 300 bytes prints `too long`. Drop it up to its `0A`.

For both, input that ends inside a message prints `incomplete N`: the number of received bytes belonging to it.

## Sample streams

Length framing, one chunk per line:

```text
01
00
02 68
69 02 00 00 01 00
05 63 61 66 C3
A9 07 00
03 61 62 63 01 00 00 02
00 01 21 01 00 03 0A
5C 00 03 00
00
```

Line framing, 27 bytes:

```text
68 69 0A 0A 61 5C 6E 62 0A 5C 5C 6E 0A
61 5C 78 62 0A 6F 6B 0A 7A 5C 0A 65 6E 64
```

## Build and check

1. Feed the length chunks. Output: `text 68 69`, `ping`, `text 63 61 66 C3 A9`, `skip type=07`, `text -`, `bad ping`, `text 0A 5C 00`, `end`. The first three chunks print nothing, and the fourth prints two lines.
2. Feed only the first 12 bytes: `text 68 69`, `ping`, `incomplete 4`. The bytes `01 01 2D` give `too big`. `01 01 2C` plus 300 bytes is accepted. The whole stream plus one `00` ends with `end`, `after end`.
3. Line framing gives: `text 68 69`, `text -`, `text 61 0A 62`, `text 5C 6E`, `bad escape`, `text 6F 6B`, `bad escape`, `incomplete 3`. Try every chunk size from 1 to 27. Then send 301 bytes `61`, `0A`, `68 69 0A`: `too long`, `text 68 69`.
4. Put the length decoder in a server on `127.0.0.1`. Send the chunks with 50 ms pauses, then all in one write: the same output. Two senders at once must not mix. A sender that closes after 12 bytes gives `incomplete 4`. Finally, split the stream at random 1000 times with a fixed seed and compare.

## Hints

- Keep one buffer per connection and take as many whole messages from it as you can.
- In line framing, read the escapes left to right. Do not search and replace.

## Extra challenge

Add a checksum (a small number that detects damage) to each frame, and reject damaged ones.
