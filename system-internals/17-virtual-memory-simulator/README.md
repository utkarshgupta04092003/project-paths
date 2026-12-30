# 17. Virtual Memory Simulator

Trace a tiny virtual memory system without modifying your computer's memory.

**Time:** about 14–20 hours

Before you start, you should know integer division and maps.

## What to build

- Use page size 16 and two physical frames.
- Allocate lower free frame first.
- Use least recently used eviction.
- Report page, offset, frame and translated address.

## Sample fixture

Reference addresses 0,17,3,34,18. Start with empty frames numbered 0 and 1.

## Build and check

1. Map 0 to physical 0 and 17 to physical 17 with two faults.
2. Map 3 to physical 3 as a hit, making page 0 most recent.
3. Map 34 to physical 18 after evicting page 1. Physical addresses may repeat across different virtual pages over time.
4. Map 18 to physical 2 by evicting page 0. Report four faults and one hit overall.

## Hints

- Keep the offset unchanged while substituting the frame number.

## Extra challenge

Add dirty pages and count simulated writebacks.
