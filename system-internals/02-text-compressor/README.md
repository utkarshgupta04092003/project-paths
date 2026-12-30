# 02. Text Compressor

Build a tool that shrinks a file and restores it exactly, using Huffman coding (common bytes get shorter bit codes). It helps people save space and see how compression works.

**Time:** about 8–12 hours

Before you start, you should know how to read and write raw bytes, use bit operations, and build a simple tree.

## What to build

- `pack input output` and `unpack input output`. Treat input as bytes. Unpacking returns the same bytes.
- Count each byte. Repeatedly join the two nodes with the lowest count. Break ties by the smallest byte value inside each node. A byte's code length is its depth in the tree. If only one byte value exists, its length is 1.
- Make codes from lengths only. Sort by (length, byte value). The first code is all zeros. Each next code is (previous + 1), shifted left by the growth in length.
- Write `HUF1`, the original length (4 bytes), the number of distinct bytes K (2 bytes), then K pairs of byte value and code length (1 byte each), sorted by byte value. Numbers are big-endian (largest part first).
- Then write the codes, filling each byte from its highest bit. Pad the last byte with zeros.
- `unpack` rejects a wrong `HUF1`, a short header, too few code bits, or extra bytes. It prints an error and creates no output file.

## Sample data

A file holding `abracadabra` (11 bytes, no line break) packs to these 23 bytes:

```text
48 55 46 31  00 00 00 0B  00 05
61 01  62 03  63 04  64 04  72 02
69 CF 68
```

The codes are `a=0`, `r=10`, `b=110`, `c=1110`, `d=1111`.

## Build and check

1. Count and build the codes. Print them for the sample and match the list above.
2. Write `pack`. Compare a hex dump (bytes shown in base 16) with the sample. It is larger than the input because of the table. Then pack `abracadabra` repeated 1000 times: 11,000 bytes become 2,895.
3. Write `unpack` and check both round trips. An empty file packs to 10 bytes: `48 55 46 31 00 00 00 00 00 00`. `zzzz` packs to 13 bytes ending `00 01 7A 01 00`.
4. Test edges. A file with each byte value 0–255 once, in order, packs to 778 bytes, and its last 256 bytes equal the input. Delete the last byte of the packed sample: `unpack` must fail. Add one byte to a good file: it must fail too.

## Hints

- The padding bits can look like real codes. The original length tells you when to stop.
- To decode, add one bit at a time until it matches a code of that length.

## Extra challenge

Compress large files in blocks, each with its own table. Compare sizes on a file whose content changes halfway.
