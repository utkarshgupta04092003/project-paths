# 24. Image Header Reader

Build a tool that tells the type and size of picture files from their first bytes, without drawing them. It helps find wrongly named or damaged files.

**Time:** about 8–11 hours

Before you start, you should know hexadecimal bytes and byte order: big-endian puts the largest part of a number first, little-endian the smallest.

## What to build

- `imginfo [--bytes] FILE...` prints `NAME: FORMAT W x H` or `NAME: ERROR`, then `N read, N failed`. Judge by content, not extension.
- PNG: signature `89 50 4E 47 0D 0A 1A 0A`, length `00 00 00 0D`, `IHDR`, width and height (4 bytes each, big-endian), 5 more bytes, then a CRC-32 (a checksum) of `IHDR` and the 13 bytes after it.
- GIF: `GIF87a` or `GIF89a`, then width and height (2 bytes each, little-endian).
- BMP: `BM`, 12 bytes to skip, header size 40 (else `unsupported`), then signed 4-byte width and height, all little-endian. Negative height prints positive, with ` top-down`.
- JPEG: `FF D8`, then segments: `FF`, a type byte (extra `FF`s may precede it), a 2-byte big-endian length that counts itself, and data. Skip by length until type `C0` or `C2`: 1 byte, then height and width (2 bytes each). Type `DA` or `D9` first is `no size`; length below 2 is `damaged`, as is any other broken structure.
- Other errors: `empty file`, `unknown format`, `incomplete header` (a known start, but the file ends early), `bad checksum`, `bad size` (zero width or height, checked last).
- `--bytes` adds `, N bytes`: how far into the file the last needed field ends. Never read the whole file.
- Exit with 0 if all succeed, 1 if any fail, 2 for bad usage or unreadable files.

## Sample files

Write a script to create these. Bytes are in hex; spaces only group them. `SIG` is the PNG signature, `IH` is `0000000D49484452`, `Z` is twelve `00` bytes, and `CRC` is computed by a library and stored big-endian.

```text
dot.png    SIG IH 00000003 00000002 0802000000 CRC
wide.png   SIG IH 00000100 00000001 0802000000 CRC
zero.png   SIG IH 00000000 00000002 0802000000 CRC
crc.png    dot.png with the lowest bit of its last byte flipped
cut.png    first 20 bytes of dot.png
dot.gif    474946383961 0300 0200
big.gif    474946383761 0001 2C01
dot.bmp    424D Z 28000000 03000000 02000000
flip.bmp   424D Z 28000000 03000000 FEFFFFFF
old.bmp    424D Z 0C000000 03000000 02000000
dot.jpg    FFD8 FFE000040000 FF FFC0000B08 0002 0003 01011100
thumb.jpg  FFD8 FFE1000B FFC000070800090009 FFC2000B08 0100 00C8 01011100
nosize.jpg FFD8 FFE000040000 FFDA0002
short.jpg  FFD8 FFE000100000
bad.jpg    FFD8 FFE00001
notes.png  the text hello
photo.jpg  a copy of dot.gif
empty.png  nothing
```

## Build and check

1. PNG and GIF: `dot.png` is `PNG 3 x 2`, `wide.png` is `256 x 1`, `big.gif` is `GIF 256 x 300`, and `photo.jpg` is `GIF 3 x 2`.
2. BMP: `dot.bmp` is `BMP 3 x 2`, `flip.bmp` adds `top-down`, and `old.bmp` is `unsupported`.
3. JPEG: `dot.jpg` is `JPEG 3 x 2` (18 bytes). `thumb.jpg` is `200 x 256` (24 bytes), not `9 x 9`.
4. All 18 files give `9 read, 9 failed`: `zero.png` bad size, `crc.png` bad checksum, `cut.png` and `short.jpg` incomplete header, `nosize.jpg` no size, `bad.jpg` damaged, `notes.png` unknown format, `empty.png` empty file, and `old.bmp` unsupported. Append 100 million `00` bytes to a copy of `dot.png`: `--bytes` still reports 33.

## Hints

- Make one "read exactly N bytes" function that reports an early end.

## Extra challenge

Add WebP's simple lossy format.
