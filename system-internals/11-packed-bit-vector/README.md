# 11. Packed Bit Vector

Build a tool that stores thousands of yes/no values using one bit each, with a small file format. It helps anyone tracking attendance, booked seats or finished jobs.

**Time:** about 8–12 hours

Before you start, you should know integer bit operations (AND, OR, XOR, shifts) and hexadecimal (base 16) bytes.

## What to build

- A vector has a length N from 0 to 1000000 (`bad length` otherwise). Indices run from 0 to N−1. Index i is in byte i÷8 (rounded down), with bit value 2^(i mod 8). Padding bits (spare bits in the last byte) are always 0.
- `new NAME N` makes an all-zero vector, replacing any old one. `set`, `clear`, `flip` and `get NAME I` work on one bit. `setrange NAME A B` sets A to B inclusive; A above B prints `bad range`.
- `count NAME` counts ones. `rank NAME I` counts ones from 0 to I inclusive. `select NAME K` prints the index of the Kth one (K starts at 1), or `none`. `next NAME I` prints the first one at or after I, or `none`.
- `and`, `or` and `xor DEST A B` combine two vectors of equal length (`length mismatch` otherwise). DEST may be A or B. `not NAME` flips all N bits.
- `save NAME` writes the bytes `42 56 30 31`, then N as 4 bytes, big-endian (largest part first), then N÷8 rounded up data bytes.
- `load NAME FILE` reads this format and clears padding bits. Wrong first four bytes, N too large, or too few or too many bytes print `bad file`.
- An index outside 0 to N−1 prints `out of range` (checked before `bad range`); an unknown name prints `no such vector`. Errors change nothing.

## Sample commands

`ann` and `bo` are gym members; each index is one day.

```text
new ann 20
new bo 20
set ann 0
set ann 3
set ann 7
set ann 8
set ann 15
set ann 16
set ann 19
set ann 3
setrange bo 5 12
```

## Build and check

1. `count ann` is 7 and `count bo` is 8. `get ann 3` is 1, `get ann 4` is 0, `set ann 20` is `out of range`. `save ann` gives `42 56 30 31 00 00 00 14 89 81 09`; bo's data bytes are `E0 1F 00`.
2. `rank ann 6` is 2, `rank ann 7` is 3, `select ann 4` is 8, `select ann 8` is `none`, `next ann 9` is 15, `next ann 19` is 19.
3. Into new vectors, `and` gives data `80 01 00` (count 2), `or` gives `E9 9F 09` (13), and `xor` gives `69 9E 09` (11). `not ann` gives `76 7E 06` (13).
4. Load a file holding `42 56 30 31 00 00 00 0A 01 FF`: count is 3 and saving gives data `01 03`. The same file without its last byte, or with one extra `00`, is `bad file`. Then `new big 1000000` and set every multiple of 3 by script. Count is 333334, `rank big 999` is 334, `select big 1000` is 2997. The file is 125008 bytes and its data starts `49 92 24`. After `not big`, count is 666666.

## Hints

- Write one function that clears padding, and call it wherever padding could become 1.
- Also test lengths 0, 8 and 16.

## Extra challenge

Store a running count for every 512 bits so `rank` and `select` stop scanning from the start.
