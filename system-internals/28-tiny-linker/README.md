# 28. Tiny Linker

Build a linker: the tool that joins separately compiled files into one program. It explains errors such as "undefined symbol".

**Time:** about 14–20 hours

Before you start, you should know hexadecimal (base 16) bytes, maps and parsing text.

## What to build

- Each object has `text` (code) and `data` bytes, and symbols (names for places): `global|weak|local NAME SECTION OFFSET`.
- A relocation `abs|rel SECTION OFFSET NAME` fills a 2-byte field, high byte first. `abs` stores the symbol's address plus the field's old value. `rel` stores symbol address + old value − (field address + 2), as a signed 16-bit number.
- Command: `link OBJECTS --lib OBJECTS`. A use of a name takes a local symbol of its own object first, then a global, then the first weak one in link order. `start` must exist.
- From the library, while some used name is unresolved, include the first member, in library order, with a global of such a name. Search from the beginning after each one.
- Layout begins at address 0x0100: all `text` in link order, then all `data`. Each non-empty section starts at a multiple of 4; gaps are 00. Library members come after named objects, in inclusion order.
- Two globals with one name are `duplicate NAME`. Report all duplicates, then all `undefined NAME`, each alphabetically. A value that does not fit its field is `out of range`. On any error write no file.
- Write the bytes from 0x0100 onward, and print each symbol's address.

## Sample objects

Objects named on the command line:

```text
object main
text A0 00 00 B0 00 00 C0 00 00
data 00 02
global start text 0
rel text 1 print
abs text 4 count
rel text 7 halt
abs data 0 msg
object util
text D0 00 00 E0 F0
data 48 49 00
global print text 0
global msg data 0
weak count data 2
local tmp text 3
abs text 1 tmp
object count
data 00 07
global count data 0
local tmp data 0
```

Library:

```text
object flush
text 80 00 00 00 00
global flush text 0
abs text 1 msg
rel text 3 print
object unused
text 70
global square text 0
global print text 0
object stop
text 90 00 00
global halt text 0
rel text 1 flush
```

## Build and check

1. `link main util count --lib flush unused stop` includes `stop`, then `flush`, not `unused`. Addresses: start 0100, print 010C, halt 0114, flush 0118, msg 0124, count 0128.
2. The 42 output bytes are:

```text
A0 00 09 B0 01 28 C0 00 0B 00 00 00 D0 01 0F E0
F0 00 00 00 90 00 01 00 80 01 24 FF EF 00 00 00
01 26 00 00 48 49 00 00 00 07
```

3. Without `util`, the only error is `undefined msg`. Naming `util` twice gives `duplicate msg`, `duplicate print`. Without `count`, the file is 39 bytes and bytes 4–5 (from 0) are `01 26`.
4. With order `util main count`, start is 0108 and bytes 8–10 are `A0 FF F5`. With base address 0xFFF0 and the original order, the link is `out of range`.

## Hints

- First choose the objects, then place them, then patch the fields.
- Keep local names in a separate map for each object.

## Extra challenge

Remove sections that cannot be reached from `start` through relocations.
