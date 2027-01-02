# System Internals

Build small versions of the tools that programs depend on: caches, shells, servers, databases, virtual machines, memory and file systems, linkers, text editors and renderers. These projects suit students who can already write small programs. Afterwards you can explain how these tools work, and test your own against exact bytes, traces and pictures.

## Before you start

Know one programming language well enough to use functions, lists, maps, and files. Install its compiler or interpreter, a text editor, and a terminal. A tool that shows file bytes in hexadecimal (base 16) helps. Project 14 also needs threads or async tasks. Projects 26 and 27 use simple coordinate geometry. Build each core yourself, without a library that does the main job. All projects work offline; projects about networks use your own computer or a simulation.

## Projects

| Project | What you'll practice | Time |
| :--- | :--- | ---: |
| [01. Cache with a Size Limit](01-cache-with-a-size-limit/) | Maps, linked lists, eviction | 4–7 hours |
| [02. Text Compressor](02-text-compressor/) | Bits, trees, binary files | 8–12 hours |
| [03. Tiny Calculator Language](03-tiny-calculator-language/) | Tokens, parsing, evaluation | 10–14 hours |
| [04. Mini Shell](04-mini-shell/) | Processes, pipes, redirection | 14–20 hours |
| [05. HTTP Server from Sockets](05-http-server-from-sockets/) | Sockets, protocols, concurrency | 16–22 hours |
| [06. Key-Value Database with a Log](06-key-value-database-with-a-log/) | Durability, recovery, compaction | 18–24 hours |
| [07. Mini Git](07-mini-git/) | Hashes, snapshots, branches | 20–28 hours |
| [08. Task Scheduler Simulator](08-task-scheduler-simulator/) | Queues, scheduling rules, measurement | 18–24 hours |
| [09. Memory Allocator Simulator](09-memory-allocator-simulator/) | Headers, splitting, merging | 22–30 hours |
| [10. Small SQL Database Engine](10-small-sql-database-engine/) | Query parsing, storage, indexes | 30–40 hours |
| [11. Packed Bit Vector](11-packed-bit-vector/) | Bit operations, rank and select, file layout | 8–12 hours |
| [12. Pattern Matcher from a State Machine](12-pattern-matcher-from-a-state-machine/) | State machines, pattern parsing, search | 12–16 hours |
| [13. Toy Resolver Cache](13-toy-resolver-cache/) | Expiry times, alias chains, stale answers | 12–16 hours |
| [14. Worker Pool with Backpressure](14-worker-pool-with-backpressure/) | Threads, bounded queues, retries, shutdown | 13–18 hours |
| [15. Garbage Collector Simulator](15-garbage-collector-simulator/) | Reachability, generations, weak references | 13–18 hours |
| [16. Bytecode Virtual Machine](16-bytecode-virtual-machine/) | Assembling, stack frames, traps | 16–22 hours |
| [17. Virtual Memory Simulator](17-virtual-memory-simulator/) | Paging, TLB, page replacement | 14–20 hours |
| [18. Fixed-Record External Sort](18-fixed-record-external-sort/) | Binary records, sorted runs, merge passes | 14–20 hours |
| [19. Reliable Datagram Simulator](19-reliable-datagram-simulator/) | Packets, timers, sliding window | 15–20 hours |
| [20. Original Toy CPU Emulator](20-original-toy-cpu-emulator/) | Instruction decoding, flags, debugging | 14–20 hours |
| [21. Embedded File Volume](21-embedded-file-volume/) | Block chains, directory layout, damage checks | 15–22 hours |
| [22. Ring Buffer](22-ring-buffer/) | Circular storage, wraparound | 5–8 hours |
| [23. Bloom Filter](23-bloom-filter/) | Probable membership, false alarms | 6–9 hours |
| [24. Gap Buffer Text Editor Core](24-gap-buffer-text-editor-core/) | Editable text storage | 9–13 hours |
| [25. CPU Cache Simulator](25-cpu-cache-simulator/) | Cache lines, sets, hit rates | 11–16 hours |
| [26. Software Triangle Renderer](26-software-triangle-renderer/) | Filling pixels, edge rules | 10–15 hours |
| [27. Glyph to Pixels](27-glyph-to-pixels/) | Outlines, holes, curves | 12–17 hours |
| [28. Tiny Linker](28-tiny-linker/) | Symbols, relocation | 14–20 hours |
| [29. B-Tree Index](29-b-tree-index/) | Splits, ordered scans | 16–22 hours |
| [30. Copy on Write Memory](30-copy-on-write-memory/) | Shared pages, first write | 10–15 hours |

## Suggested order

Start with 01, then 02 and 03 for bytes and parsing. If short of time, choose 01, 03, and 06. Among 01–10, save 10 for last; it reuses ideas from 03 and 06.

Projects 11–21 can follow once you have done 01–03, in any order, using these paths:

- Bytes and storage: 11, 18, 21.
- Languages and processors: 12, 16, 20.
- Memory: 15, 17.
- Networks and concurrency: 13, 14, 19.

Projects 22–30 also follow 01–03:

- Data structures: 22, 23, 24, then 29.
- Memory and processors: 25, 30.
- Drawing: 26, then 27.
- Building programs: 28, ideally after 16.

[See all categories](../README.md)
