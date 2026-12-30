# System Internals

Build small versions of the tools that programs depend on: caches, shells, servers, and databases. These projects suit students who can already write small programs. Afterwards you can explain how these tools work, and test your own against exact bytes and traces.

## Before you start

Know one programming language well enough to use functions, lists, maps, and files. Install its compiler or interpreter, a text editor, and a terminal. A tool that shows file bytes in hexadecimal (base 16) helps. Build each core yourself, without a library that does the main job.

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
| [11. Packed Bit Vector](11-packed-bit-vector/) | bit indexing and binary layout | 6–9 hours |
| [12. Pattern Matcher from a State Machine](12-pattern-matcher-from-a-state-machine/) | finite automata and matching | 10–15 hours |
| [13. Toy Resolver Cache](13-toy-resolver-cache/) | name data and expiry semantics | 10–15 hours |
| [14. Worker Pool with Backpressure](14-worker-pool-with-backpressure/) | bounded queues and drain semantics | 12–17 hours |
| [15. Garbage Collector Simulator](15-garbage-collector-simulator/) | reachability and cycles | 13–19 hours |
| [16. Bytecode Virtual Machine](16-bytecode-virtual-machine/) | stack frames and instruction traces | 14–20 hours |
| [17. Virtual Memory Simulator](17-virtual-memory-simulator/) | page translation and replacement | 14–20 hours |
| [18. Fixed-Record External Sort](18-fixed-record-external-sort/) | disk-backed runs and merge | 15–22 hours |
| [19. Reliable Datagram Simulator](19-reliable-datagram-simulator/) | sequence numbers and retransmission | 16–22 hours |
| [20. Original Toy CPU Emulator](20-original-toy-cpu-emulator/) | instruction decoding and execution traces | 16–23 hours |
| [21. Embedded File Volume](21-embedded-file-volume/) | block allocation and file metadata | 17–24 hours |

## Suggested order

Start with 01, then 02 and 03 for bytes and parsing. If short of time, choose 01, 03, and 06. Save 10 for last; it reuses ideas from 03 and 06.

Projects 11 onward cover additional skills. Pick them by the guide's prerequisites and time estimate.

[See all categories](../README.md)
