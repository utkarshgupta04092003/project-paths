# 17. Virtual Memory Simulator

Build a simulator of paging: how a computer lets programs use more memory than it has by keeping parts on disk. It helps explain why some programs suddenly become slow.

**Time:** about 14–20 hours

Before you start, you should know integer division, maps and byte arrays.

## What to build

- Processes 1 and 2 each have addresses 0–255, split into 16-byte pages. Physical memory has 3 frames (page-sized slots) by default.
- Byte a of process p starts on the simulated disk as `(a + 100×(p−1)) mod 256`.
- `R p a` reads; `W p a v` writes. Numbers out of range print `bad input`. Pages 12–15 print `segfault`. Writing pages 0–1 prints `protection`. These change nothing and are not counted.
- A TLB (small cache of page-to-frame entries) holds 2 entries, keyed by process and page, dropping the least recently used.
- Count `tlb` if the TLB has the page; else `hit` if it is in a frame; else `fault`. A fault uses the lowest free frame, or evicts a page: `lru` (least recently accessed) or `fifo` (loaded longest ago).
- Writing marks a page dirty. Evicting a dirty page saves it to disk (`writeback`) and every evicted page leaves the TLB.
- Print `page= off= frame= phys= value=`, then `tlb`, `hit` or `fault`, plus `evict=p:page` and `writeback` when they happen. `phys` is frame×16+offset.
- `flush` writes back all dirty pages still in frames.

## Sample trace

```text
R 1 0
R 1 35
W 1 36 7
R 1 1
R 2 35
R 1 52
R 1 36
W 2 80 200
R 1 53
R 1 0
W 1 5 9
R 1 200
R 2 81
R 2 35
R 1 36
W 1 160 5
R 2 80
```

## Build and check

1. Run lines 1–5 with `lru`. Physical addresses are 0, 19, 20, 1, 35; values 0, 35, 7, 1, 135. Results: fault, fault, tlb, tlb, fault.
2. Finish the `lru` run. Line 6 prints `page=3 off=4 frame=1 phys=20 value=52 fault evict=1:2 writeback`. Line 7 reads 7. Lines 11 and 12 are `protection` and `segfault`. Line 17 reads 200. Totals: 2 tlb, 2 hit, 11 fault, 2 writeback. `flush` makes writebacks 3.
3. Restart with `fifo`. Line 6 evicts 1:0; line 7 is `hit`; line 8 evicts 1:2 with writeback; line 15 evicts 2:5 with writeback. Totals: 3 tlb, 2 hit, 10 fault, 2 writeback.
4. Read pages 1,2,3,4,1,2,5,1,2,3,4,5 of process 1 (address = page×16), restarting each run. `fifo` faults 9 times with 3 frames but 10 with 4. `lru` faults 10 times with 3 frames and 8 with 4.

## Hints

- Keep disk, frames, page table and TLB as separate structures.
- After eviction, a stale TLB entry gives wrong data, not a crash.

## Extra challenge

Add the `clock` policy, which approximates LRU with one used bit per frame, and compare fault counts.
