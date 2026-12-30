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

## Suggested order

Start with 01, then 02 and 03 for bytes and parsing. If short of time, choose 01, 03, and 06. Save 10 for last; it reuses ideas from 03 and 06.

[See all categories](../README.md)
