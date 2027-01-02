# 15. Bad Network Proxy

Build a TCP proxy (a program in the middle that passes bytes on) that damages connections on purpose. It helps developers test how their programs behave on a bad network.

**Time:** about 11–16 hours

Before you start, you should know TCP sockets, handling several connections at once, and that TCP is a stream of bytes with no message borders.

## What to build

- The proxy listens on one port of 127.0.0.1 and connects each client to a target on another local port. Number connections from 1 as they arrive.
- A script file gives faults by connection number and direction: `up` is client to server, `down` is server to client. Byte positions start at 0 and count the bytes entering the proxy in that direction.
- `delay MS`: send each byte no sooner than MS after it arrived, in order.
- `chunk K`: write at most K bytes at a time.
- `drop FROM LEN`: throw away LEN bytes from position FROM.
- `cut N`: after passing on the bytes before position N, close both sides. A shorter stream is not cut.
- `stall N`: never pass on position N or later, or the end of that stream. Keep the connection open until a side closes it.
- `refuse`: close the client at once, without contacting the target.
- When one side finishes sending, pass that on after its waiting bytes. The other direction stays open.
- Hold at most 64 KiB per direction, then stop reading until there is room. A slow connection must not block others.
- A bad script line stops the proxy at start, naming the line. An unreachable target closes only that client.

## Sample script

Write an echo server (it returns what it gets) and a client. The client sends `0123456789` ten times (100 bytes), says it has finished sending, and reads until the end or 2 s of silence.

```text
conn 2 up chunk 7
conn 3 down delay 300
conn 4 up drop 10 5
conn 5 down cut 25
conn 6 up stall 40
conn 7 refuse
conn 8 up drop 95 20
conn 9 up drop 3 4
conn 9 down cut 12
```

## Build and check

1. Pass bytes both ways. Connections 1 and 2 return the same 100 bytes. The proxy's log shows at most 7 bytes per upward write on connection 2.
2. Add delay, drop and cut. Connection 3 returns 100 bytes, none before 300 ms. Connection 4 returns 95 bytes starting `012345678956789`. Connection 5 returns exactly `0123456789012345678901234`, then ends.
3. Add stall and refuse. Connection 6 gets 40 bytes, then times out. While it waits, connection 7 opens and gets no data, and the server never sees it. Connection 8 returns 95 bytes. Connection 9 returns `012789012345`.
4. Restart with only `conn 1 down delay 100`. Send 1 MiB of repeated bytes 0–255, reading while sending. All of it returns unchanged, taking at least 1.5 s. Your proxy reports a highest buffer of no more than 65536 bytes per direction. Then stop the echo server: a new client is closed (allow 5 s), and the proxy keeps running.

## Hints

- Store each block with the time it may leave. One reader and one writer per direction is enough.
- Closing a socket that still has unread data can reset it and lose bytes you sent. Read and discard first.

## Extra challenge

Add `loss` for a UDP version: drop chosen datagram numbers, and compare how your program copes.
