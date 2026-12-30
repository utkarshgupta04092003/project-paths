# 18. Fixed-Record External Sort

Build a sorter for score files too large to hold in memory, using temporary files on disk. Databases use the same method.

**Time:** about 14–20 hours

Before you start, you should know binary files and priority queues (structures that give the smallest item next).

## What to build

- A record is 8 bytes: score (2 bytes, signed two's complement, big-endian, meaning high byte first), then name (1–6 letters `A–Z`, padded with spaces).
- `pack` turns text lines `score name` into records. `sort INPUT OUTPUT M K` sorts by score, lowest first. Equal scores keep input order.
- Make runs (sorted temporary files) by reading M records at a time. Then merge in passes: take up to K consecutive runs, in order, per group. A group of one run is carried forward without rewriting. Repeat until one run remains. M ≥ 1, K ≥ 2.
- Never hold more than M records while making runs, or more than one record per input run while merging.
- A file size not divisible by 8 prints `bad size`; a bad name prints `bad record N` (counted from 0).
- Write output to a temporary file and rename it at the end. After success or error, remove all temporary files. An error keeps the previous output.
- Print `runs=R passes=P written=W`, where W counts records written to runs and merge results. Empty input gives empty output and all zeros.

## Sample input

In this order, shown three per line:

```text
50 ANA       20 BOB       -5 CAT
20 DEV       70 EVE       0 FAY
20 GUS       50 HAL       -32768 IVY
32767 JON    20 KIM       -5 LEO
70 MIA       0 NED        50 OTO
1 PIA        -1 QUI       20 RAJ
```

## Build and check

1. `pack` gives 144 bytes; the first record is `00 32 41 4E 41 20 20 20`. With M=4, run 1 is CAT, BOB, DEV, ANA and run 5 is QUI, RAJ.
2. With M=4, K=3, the first pass gives IVY CAT LEO FAY BOB DEV GUS KIM ANA HAL EVE JON, and QUI NED PIA RAJ OTO MIA.
3. Final order: IVY CAT LEO QUI FAY NED PIA BOB DEV GUS KIM RAJ ANA HAL OTO EVE MIA JON. Output starts `80 00 49 56 59 20 20 20 FF FB`. It reports `runs=5 passes=2 written=54`. With M=2, K=2 the output is identical: `runs=9 passes=4 written=84`.
4. Add a test switch that fails after the first pass: old output and no temporary files remain. Change byte 26 (from 0) of the packed input to `61`: `bad record 3`. Remove the last byte: `bad size`. Then generate 100000 records for i from 0: score `(i×7919 mod 1000) − 500`, name = i as five base-26 letters (A=0, high digit first). Sort with M=1000, K=8: `runs=100 passes=3 written=400000`. The first two records are `FE 0C` with `AAAAA` and `AABMM`; the last is `01 F3` with `AFQYB`.

## Hints

- When scores tie during a merge, take the earlier run.
- Comparing raw bytes puts negative scores in the wrong place.

## Extra challenge

Use replacement selection to make longer runs with the same memory.
