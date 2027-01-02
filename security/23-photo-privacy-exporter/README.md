# 23. Photo Privacy Exporter

Build a tool that copies photos without hidden details such as location. It helps people share a picture without sharing where they live.

**Time:** about 10–15 hours

Before you start, you should know how to read and write bytes, hexadecimal (base 16) and an image library.

## What to build

- Take an input folder and a new or empty output folder (otherwise stop). Never change sources.
- Detect PNG or JPEG by first bytes, not name; otherwise report `not_image`. Do not re-compress pixels.
- A PNG is made of chunks (labelled blocks). Keep only `IHDR`, `PLTE`, `tRNS`, `gAMA`, `sRGB`, `IDAT` and `IEND`. An unknown critical chunk (first letter uppercase) means `unsupported`. A wrong checksum (CRC) or no `IEND` means `damaged`.
- A JPEG is made of segments. Remove every `APPn` (`FF E0`–`FF EF`) and comment (`FF FE`) segment. Keep the rest through the end marker `FF D9`; without it, `damaged`.
- Copy nothing after either end.
- Exif (a photo's details block) may hold Orientation 1–8: how to turn the picture. For 2–8, write a new 26-byte block (8-byte header, tag count, that one tag, four zero bytes) before the first `IDAT`, or after the JPEG start. Otherwise write none.
- Name outputs `photo-001` and so on, in source name order, with `.png` or `.jpg` by content. Failed files use no number and leave no output.

## Sample files

Save a 40×20 picture, left half red, right half blue, as `base.png` and `base.jpg` without metadata, outside the input folder. Script the input files below, inserting after `IHDR` or the JPEG start, with correct lengths and checksums.

`EXIF(n)` is this 63-byte block with orientation digit `n`, a location tag and the text `zz-home`:

```text
4D4D002A 00000008 0002
0112 0003 00000001 000n0000
8825 0004 00000001 00000026
00000000 0001
0001 0002 00000002 4E000000
00000000 7A7A2D686F6D65
```

In PNG it fills an `eXIf` chunk. In JPEG, an `APP1` segment holds `45 78 69 66 00 00`, then the block.

| File | Made from |
| :--- | :--- |
| `a.png` | base |
| `b.png` | base, `tEXt` containing `zz-author`, and a `tIME` chunk |
| `c.png` | base, `EXIF(6)` |
| `d.png` | base, then `zz-trailing` |
| `e.png` | base with one `IHDR` checksum byte changed |
| `f.png` | base, empty chunk named `ZzZz` |
| `g.jpg` | base, `EXIF(1)` |
| `h.jpg` | base, `EXIF(6)`, comment `zz-note` |
| `i.jpg` | base, `APP1` XMP (another details format) containing `zz-xmp`, then `zz-trailing` at the end |
| `j.jpg` | base without its last two bytes |
| `k.jpg` | base, `EXIF(9)` |
| `l.jpg` | the text `zz-not-a-photo` |
| `m.jpg` | copy of `b.png` |

## Build and check

1. Clean PNGs. `a` to `d` become `photo-001.png` to `photo-004.png`. 001, 002 and 004 are identical; 003 is 38 bytes longer.
2. Add failures and content detection. `e` is `damaged`, `f` is `unsupported`, `m` becomes a `.png` identical to 001.
3. Clean JPEGs. Nine outputs: `g`, `h`, `i`, `k` become 005–008, `m` becomes 009. `j` is `damaged` and `l` is `not_image`. 005, 007 and 008 are identical; 006 is 36 bytes longer.
4. Inspect with a trusted metadata reader. No output has a location tag or contains `zz-`. Only 003 and 006 report orientation 6; a browser shows 006 as 20×40 with red on top. Ignoring orientation, decoded pixels match the base. A second run into the same folder stops.

## Hints

- Copy allowed parts; do not delete known ones.
- In JPEG image data, `FF 00` and `FF D0`–`FF D7` are not new segments.

## Extra challenge

Report what was removed, without printing private values.
