# 09. Memory Allocator Simulator

Build a memory allocator (code that hands out and takes back blocks) inside one byte array. It helps programmers understand wasted and reusable memory.

**Time:** about 22–30 hours

Before you start, you should know how to work with byte arrays, offsets (positions counted from 0), and linked records.

## What to build

- Use 1024 bytes. Each block has an 8-byte header: payload (usable) size in 4 bytes, big-endian; a used flag of 0 or 1; three zeros. Keep no separate block list.
- `alloc NAME SIZE` rounds SIZE up to a multiple of 8 and prints the payload offset. Start the program with strategy `first` (lowest fitting block), `best` (smallest), or `worst` (largest). Ties use the lowest offset.
- Split when at least 16 bytes would remain; otherwise give the whole block. Fill the payload with NAME's first character.
- `free NAME` merges touching free blocks.
- `resize NAME SIZE`: shrink in place, splitting by the rule above and merging the freed part with a free block directly after. To grow, first use a free block directly after. Otherwise allocate elsewhere, copy the old payload, then free the old block. A failed resize changes nothing.
- `dump` prints `header payload-size used|free name`. `stats` prints used and free payload bytes, largest free payload, and block count.
- Errors: `invalid size` (below 1), `name in use`, `not allocated`, `out of memory`.

## Sample commands

```text
alloc a 100
alloc b 240
alloc c 48
alloc d 300
alloc e 100
free b
free d
```

## Build and check

1. Run the sample. Allocations return 8, 120, 368, 424, 736. Stats: used 256, free 720, largest 304, blocks 6.
2. Run it under each strategy, then `alloc f 150`. Offsets are: first 120, best 848, worst 424. Then `alloc g 290` returns 424 under first and best, but fails under worst.
3. From the sample state, `free c` gives a free block at header 112 of size 608. Then free `a` and `e`: one free block of 1016. `free a` again gives `not allocated`.
4. From the sample state with `first`, run `resize c 100`, `resize c 20`, `resize a 500` (fails), `resize a 300`, `resize e 300`. `dump` shows: `0 304 used a`, `312 40 free`, `360 24 used c`, `392 304 used e`, `704 312 free`. The first 104 bytes of e still hold `e`. In a fresh run, try `alloc p1 8` to `alloc p100 8`: 64 succeed. Free the odd-numbered ones; `alloc x 16` fails with 256 bytes free. Free the rest: one block of 1016.

## Hints

- Write one function that checks all blocks add to 1024, and call it after every command.
- Walk from offset 0 to find a previous block.

## Extra challenge

Store free-block links inside free payloads and compare how many blocks each search visits.
