# 01. Echo Server and Client

Build two programs that talk to each other: a server that sends your text back with a line number, and a client that sends it. It is the first step towards chat, web and game servers.

**Time:** about 5–8 hours

Before you start, you should know functions, loops, lists, reading a file, and how to open two terminal windows. No networking knowledge is needed.

## What to build

Some words first. A **server** waits for connections and a **client** starts one. The address `127.0.0.1` always means your own computer. A **port** is a number that picks one program there. A **socket** is your program's end of a connection. **TCP** is the rule set that delivers bytes between sockets in order.

- The server listens on `127.0.0.1`, port 5000. A line is the bytes before a line feed (`\n`). Remove one carriage return (`\r`) before it, if present.
- For each ordinary line, reply `N: text`. N counts the ordinary lines of this connection, from 1. An empty line gets `N: (empty)`. Keep spaces as they are.
- The line `STATS` gets `lines=N clients=C`: this connection's ordinary lines so far, and connections open now. It is not counted.
- The line `QUIT` gets `BYE`, then the server closes that connection. Lower the client count before sending `BYE`.
- A line over 100 bytes gets `TOO LONG` once and is not counted.
- Serve several clients at once. A silent or suddenly closed client must not stop the others.
- The client sends lines from the keyboard or a file, waits for one reply each, and prints it. It stops after `BYE`. It prints `cannot connect` or `server closed` instead of crashing.

## Sample lines

Make `lines.txt` with a program. Replace `<100 a>` with 100 letters `a`, and `<101 b>` with 101 letters `b`. The third line is empty, and the fourth starts with two spaces.

```text
hello
Hello again

  two spaces first
STATS
quit
<100 a>
<101 b>
STATS
QUIT
after quit
```

## Build and check

1. Start a client with no server: `cannot connect`. Start the server, then a client, and type `hello`: you get `1: hello`. Stop both.
2. Restart the server and run the client on `lines.txt`. Replies in order: `1: hello`, `2: Hello again`, `3: (empty)`, `4:   two spaces first`, `lines=4 clients=1`, `5: quit`, `6: ` followed by the 100 letters, `TOO LONG`, `lines=6 clients=1`, `BYE`. The last line is never sent.
3. Open keyboard client X and type `one`, `two`: `1: one`, `2: two`. Leave it open. Run `lines.txt` in client Y: the same replies as step 2, but both `STATS` replies say `clients=2`. Then `STATS` in X gives `lines=2 clients=1`.
4. Open client Z and send `hi`: `1: hi`. X's `STATS` says `clients=2`. Kill Z's terminal; a second later it says `clients=1`. From a test script, send `ab`, wait a second, send `c\r\n`: get `1: abc`. Send `x\ny\n` in one write: get `2: x`, `3: y`. Stop the server: X prints `server closed` on its next line. The server must start again at once.

## Hints

- One read can give you part of a line, or several lines. Keep the leftover bytes for each connection.
- A **thread** (a part of a program that runs alongside others) per client is the simplest way. Protect the shared client count.
- "Address already in use" after a restart? Look up the socket option for reusing an address.

## Extra challenge

Close a connection that sends nothing for 60 seconds, and make that time a setting.
