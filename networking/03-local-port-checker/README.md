# 03. Local Port Checker

Build a tool that checks which services on your own computer are up, and whether each is the one you expect. It helps a developer who runs several local programs.

**Time:** about 6–9 hours

Before you start, you should know how to open and accept a TCP connection, and read CSV files. Project 01 covers the sockets.

## What to build

A **port** is a number that picks one program on a computer. Your checker only ever connects to `127.0.0.1`. Give it no option for another address.

- Accept ports and ranges such as `6103,6100-6101`. Remove repeats and print in number order. A port outside 1–65535, a reversed range or other text prints `bad ports`.
- Wait up to 5 seconds to connect. A refused connection is `closed`. No answer at all is `no reply`.
- After connecting, wait 2 seconds for one line. If none came, send `PING\n` and wait 2 more seconds.
- A line `PONG` means `open pong`. Any other line means `open banner TEXT`. No line means `open silent`. If the other side closes before a line, it is `open hangup`.
- Compare with `expected.csv`. `pong`, `silent` and `hangup` must match that state. Other values match a banner that starts with them.
- Mark each result `ok`, `WRONG` (open but not matching), `MISSING` (expected, but closed or no reply), `UNEXPECTED` (open, not listed) or `-` (closed, not listed).
- Check at most 10 ports at once.

## Sample services

Write a second program that opens these on `127.0.0.1`. `greet` sends its line at once. `late N` sends it after N seconds. `pong` answers `PING` with `PONG`. `quiet` sends nothing. `hangup` closes at once. `off` does not listen.

| Port | Behaviour | Expected |
| :--- | ---: | ---: |
| 6100 | greet `SSH-lab 1` | `SSH-lab` |
| 6101 | greet `220 mail ready` | `220` |
| 6102 | off | `220 queue` |
| 6103 | pong | `pong` |
| 6104 | quiet | `silent` |
| 6105 | off | |
| 6106 | greet `hello` | |
| 6107 | late 1 `slow ok` | `slow` |
| 6108 | late 3 `too slow` | `pong` |
| 6109 | hangup | `silent` |
| 6110 | late 6 `zzz` | `silent` |
| 6111 | off | |

`expected.csv` has the columns `port,expected`. An empty cell above means the port is not in the file.

## Build and check

1. Check `6103,6100-6101,6101`: three lines, for 6100, 6101 and 6103. All are `ok`. `6105-6100`, `0`, `65536` and `abc` print `bad ports`.
2. Check `6104-6110`: 6104 silent `ok`, 6105 closed `-`, 6106 banner `hello` `UNEXPECTED`, 6107 banner `slow ok` `ok`, 6108 banner `too slow` `WRONG`, 6109 hangup `WRONG`, 6110 silent `ok`.
3. Check `6100-6111`. It adds 6102 closed `MISSING` and 6111 closed `-`. Totals: 6 `ok`, 2 `WRONG`, 1 `MISSING`, 1 `UNEXPECTED`, 2 `-`. The run takes under 15 seconds.
4. Stop the service program and check again: every port is closed, with 9 `MISSING` and 3 `-`. Using a fake connect function that never answers, show that a port prints `no reply` and is marked like closed.

## Hints

- Some systems, such as Windows, take about 2 seconds to refuse a local connection. Do not make the connect wait shorter than that.
- One read may return only part of a line.
- The service program must survive a client that left early.

## Extra challenge

Add a watch mode that checks every 10 seconds and prints only changes.
