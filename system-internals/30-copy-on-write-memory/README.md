# 30. Copy on Write Memory

Build a simulator where a copied process shares memory until someone writes. This is how systems can duplicate a large program almost at once.

**Time:** about 10–15 hours

Before you start, you should know arrays, maps and counting references (how many users something has).

## What to build

- Memory has F frames (blocks) of 4 characters, numbered 1 to F, plus frame 0: a permanent zero frame reading `....`.
- `new P N` makes process P with pages 0 to N−1 (N from 1 to 64), all pointing to frame 0. It uses no frame.
- `fork P C` gives new process C the same page-to-frame links. No frame is copied.
- `write P page offset char`: if the page is marked shared, or its frame is not 0 and has one user, write in place. Otherwise copy the frame to the lowest free one, point this page there, then write. Copy even if the character does not change.
- `shm P page` marks a page shared; a page already marked stays as it is. Otherwise, if its frame is 0 or has several users, first copy it as above. `fork` gives the child the same mark, so both see later writes.
- `exit P` removes its links. A frame with no users becomes free.
- If a copy needs a frame and none is free, print `out of memory` and change nothing.
- Also: `read P page offset`, `dump P` (each page's frame, user count, mark and text) and `stats` (frames used, without frame 0, and copies made).
- Print `no such process`, `process exists` or `bad address` when needed.

## Sample commands

F = 5.

```text
new a 3
write a 0 0 H
write a 0 1 i
write a 1 0 X
fork a b
write b 0 0 Y
write a 0 0 Z
fork b c
write a 1 0 X
shm c 2
fork c d
write d 2 0 S
read c 2 0
write b 2 0 Q
exit a
write b 2 0 Q
write c 1 0 W
exit b
write d 1 0 V
exit d
write c 0 0 K
write c 2 0 T
exit c
```

## Build and check

1. Lines 1–4: a's pages are in frames 1 (`Hi..`), 2 (`X...`) and 0. Two frames used, 2 copies.
2. Lines 5–9: a's pages read `Zi..` (frame 1) and `X...` (frame 4). b and c read `Yi..` from frame 3. Frame 2 has 2 users. Four frames used, 4 copies.
3. Lines 10–16: line 13 prints `S`. Line 14 is `out of memory`. After line 15, 3 frames are used. Line 16 puts b's page 2 in frame 1. Four used, 6 copies.
4. Lines 17–23: line 17 copies into frame 4. Lines 19, 21 and 22 copy nothing. After line 20, 3 frames are used; after line 23, none, with 7 copies. Then restart with F=1000: `new p 64`, write once to every page, fork 9 children and let all 10 processes write to page 0. There are 73 copies and 73 frames used.

## Hints

- A frame's user count must equal the number of pages pointing to it. Check this after every command.
- Find the free frame before changing any link.

## Extra challenge

Add `protect` to make a page read-only, and decide how `fork` and `shm` treat it.
