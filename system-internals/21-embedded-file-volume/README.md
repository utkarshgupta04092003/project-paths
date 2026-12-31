# 21. Embedded File Volume

Build a tiny file system inside one ordinary file, with a damage checker. Small devices and game save files use similar layouts.

**Time:** about 15–22 hours

Before you start, you should know binary files and byte offsets (positions counted from 0).

## What to build

- The volume is 376 bytes: `56 4F 4C 31` and four zeros; 6 directory slots of 16 bytes from offset 8; a 16-byte block table from 104; then 16 data blocks of 16 bytes from 120. Blocks are numbered 1–16.
- A slot is: used (1 byte, `01`), name (10, ASCII padded with 0), size (2, high byte first), first block (1, 0 if empty), two zeros.
- Table byte n describes block n: `00` free, `FF` last block of a file, otherwise the next block number.
- `write NAME TEXT` creates or replaces; `append NAME TEXT` extends; `read`, `delete`, `rename OLD NEW`, `list` (slot order: name, size, blocks). Names are 1–10 of `a-z 0-9 .`.
- New files take the lowest free slot. New blocks are the lowest free ones, ascending. Replacing keeps the slot and may reuse its old blocks. `append` fills the last block first.
- A written block's unused bytes become 0. `delete` zeroes the slot and table bytes but leaves data.
- Check `bad name`, then `no slot`, then `no space`. Missing files print `not found`; renaming onto another file prints `exists`. Errors change nothing.
- `check` follows each file in slot order and reports its first problem: `NAME: bad block` (number outside 1–16, or marked free), `NAME: loop`, `NAME: shared block N` (used by an earlier file), or `NAME: wrong length` (block count does not fit size). Then list `orphan N` (not free, in no file). Else print `ok`.

## Sample commands

`A*40` means forty letters `A`; `write e` has empty text.

```text
write a A*40
write b hello
write c C*16
write e
delete a
write d D*50
append b _and_goodbye
```

## Build and check

1. After line 4: `a` uses blocks 1,2,3; `b` 4; `c` 5; `e` none. Read each back.
2. After line 7: `d` uses 1,2,3,6 in slot 0; `b` is 17 bytes in 4,7. Offset 8 holds `01 64 00 00 00 00 00 00 00 00 00 00 32 01 00 00`. The table is `02 03 06 07 FF FF FF` then nine `00`. Save a copy and reload it.
3. `write f F*150` is `no space`. `write f F*144` takes 8–16. `write g x` is `no space`; `write g` works; `write h` is `no slot`. `write d D*65` is `no space`; `write d D*64` works. Append 15 letters to `b`: 32 bytes, same blocks.
4. On fresh copies of the saved image, set one byte then `check`: offset 106 to `02` gives `d: loop`, `orphan 6`; 108 to `04` gives `c: shared block 4`; 109 to `00` gives `d: bad block`; 113 to `FF` gives `orphan 10`; 20 to `64` gives `d: wrong length`.

## Hints

- Plan all block changes in memory, check space, then write.
- Run `check` after every command while testing.

## Extra challenge

Make updates survive a crash by building a new image and renaming it over the old one.
