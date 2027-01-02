# 05. Terminal Chat Room

Build a chat server and a terminal client for a small group, with names, private messages and notices when people leave.

**Time:** about 10–14 hours

Before you start, you should know TCP sockets, reading line by line, and doing two things at once with threads or async tasks. Projects 01 and 04 prepare you.

## What to build

The server listens on `127.0.0.1`, port 6300. Each message is one line ending in `\n`.

- A client first sends `NAME x`: 1–12 letters, digits or `_`. Replies are `OK x`, `ERR bad name` or `ERR taken`. Names ignore case when compared, but are shown as typed. Anything else first gets `ERR name first`.
- Only named clients receive messages. A join sends `* x joined` to the others.
- An ordinary line goes to all others as `x: text`. Ignore empty lines. Over 200 bytes gets `ERR too long`.
- After `OK`, a newcomer gets the last 5 ordinary chat lines, each starting `(old) `, as they were first sent.
- `/msg y text` sends `(from x) text` to y and `(to y) text` to you. An unknown y gets `ERR no such user`, and a missing part gets `ERR usage`.
- `/who` replies `WHO` and all names, sorted ignoring case.
- `/nick y` follows the name rules (your own name does not count as taken) and sends everyone `* x is now y`.
- `/quit` replies `BYE`, closes, and tells others `* x left`. A dropped connection tells them `* x lost`. Either frees the name.
- Other lines starting with `/` get `ERR unknown command`.
- The client shows incoming lines while you type.

## Sample script

Run in order from a test program, pausing 200 ms after each step. `c1` to `c4` are separate connections, opened at first use.

| Step | Sends |
| :--- | ---: |
| 1–2 | c1: `hi`, then `NAME Ana` |
| 3–5 | c2: `NAME ana`, `NAME b o`, `NAME Bo` |
| 6–7 | c1: `hello`, then c2: `hi ana` |
| 8–9 | c1: `/msg bo secret`, `/msg cy x` |
| 10 | c3 connects and sends nothing |
| 11–15 | c1: `three`, c2: `four`, c1: `five`, c2: `six`, c1: `seven` |
| 16 | c3: `NAME Cy` |
| 17–19 | c2: `/nick Ana`, `/nick Bob`, then c3: `/who` |
| 20–21 | c1's socket closes without `/quit`, then c3: `/quit` |
| 22–24 | c4: `NAME ana`, `/who`, `/dance` |

## Build and check

1. Steps 1–7: c1 gets `ERR name first`, `OK Ana`, `* Bo joined`, `Bo: hi ana`. c2 gets `ERR taken`, `ERR bad name`, `OK Bo`, `Ana: hello`.
2. Steps 8–9: c2 gets `(from Ana) secret`. c1 gets `(to Bo) secret`, then `ERR no such user`.
3. Steps 10–19: c3 sees nothing until step 16, then `OK Cy` and `(old)` lines for `three` to `seven`, never `secret`. c2 gets `ERR taken`. All three get `* Bo is now Bob`. `/who` gives `WHO Ana Bob Cy`.
4. Steps 20–24: c2 and c3 get `* Ana lost`. c3 gets `BYE` and c2 `* Cy left`. c4 gets `OK ana` and five history lines still naming `Ana` and `Bo`. c2 gets `* ana joined`. Then c4 gets `WHO ana Bob` and `ERR unknown command`.

## Hints

- Guard the list of clients: joins, leaves and broadcasts happen together.
- A failed send to one person must not stop a broadcast.

## Extra challenge

Give each client a limited outgoing queue and drop a client that stops reading.
