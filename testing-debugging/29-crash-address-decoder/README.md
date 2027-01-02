# 29. Crash Address Decoder

Build a tool that turns raw crash addresses into function names and line numbers. A team can then read crashes from programs shipped without source details.

**Time:** about 9–13 hours

Before you start, you should know hexadecimal (base 16) numbers, binary or linear search and text parsing.

## What to build

- A symbol map belongs to one build ID (a code for one exact program version). It lists functions as start and size, with line records. A function covers start up to, not including, start + size.
- A crash record lists loaded modules (program files in memory) with build, base address and size, then frames (addresses), newest first.
- The first frame is where the crash happened. Every later frame is a return address, just after a call, so subtract 1 before lookup.
- Find the module containing that address; none means `outside`. Offset = address − base. The line is the last record in that function at or before the offset.
- Print `function file:line`, `??` if no function matches, or `module+offset no map`, using the unadjusted offset.
- Reject overlapping functions, and a different map with an already used build ID. The same map again changes nothing.
- Group crashes by their first two output names (function only), largest group first, then earliest ID.

## Sample maps and crashes

All numbers are hexadecimal except line numbers. `f` gives start, size, name, file; pairs after it are offset:line.

```text
build a1f3
f 100 40 main app.src          100:10 118:12 130:15
f 140 60 loadOrders orders.src 140:20 160:24 180:27
f 1A0 30 parseOrder orders.src 1A0:40 1B0:42 1C8:45
f 200 20 total money.src       200:5 210:7
build b7c0
f 10 30 split text.src         10:3 28:6
f 40 10 trim text.src          40:14
build 9d22
f 100 60 main app.src          100:10
f 160 60 loadOrders orders.src 160:20
f 1C0 30 parseOrder orders.src 1C0:40
```

Modules are `shop` (size 500) and `textlib` (size 200).

| Crash | shop build@base | textlib build@base | Frames |
| :--- | ---: | ---: | ---: |
| C1 | a1f3@5000 | b7c0@9000 | 9028 51B4 5180 5130 |
| C2 | a1f3@7000 | none | 71B0 7160 7118 |
| C3 | a1f3@2000 | b7c0@A000 | A028 21B4 2180 2130 |
| C4 | c0de@5000 | none | 51B4 5180 |
| C5 | a1f3@5000 | none | 5200 51D4 5200 5140 5500 4FF0 |

## Build and check

1. Load the maps and decode C1: `split text.src:6`, `parseOrder orders.src:42`, `loadOrders orders.src:24`, `main app.src:12`.
2. C2 gives `parseOrder` line 42, `loadOrders` 20, `main` 10. C3 reads like C1. C4 gives `shop+1B4 no map` and `shop+180 no map`.
3. C5 gives `total money.src:5`, `??`, `??`, `main app.src:15`, `??`, `outside`.
4. Group: C1 with C3, then C2, C4, C5 alone. Add tests that reject both kinds of bad map.

## Hints

- The same address can decode differently at the top and lower down.
- Choose maps by build ID, never by module name.

## Extra challenge

Let one address expand into several functions that the compiler merged.

## Check your findings

| Shortcut on C1 | Right | Wrong |
| :--- | ---: | ---: |
| Do not subtract 1 (frame 3) | line 24 | line 27 |
| Use map 9d22 (frame 2) | `parseOrder` 42 | `loadOrders` 20 |
