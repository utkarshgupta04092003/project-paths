# 07. Raw HTTP Client

Build a download tool that writes web requests by hand and reads the replies from plain sockets. It shows what a browser or `fetch` does for you.

**Time:** about 11–15 hours

Before you start, you should know TCP sockets, hexadecimal numbers and byte buffers. Project 04 helps. Use no HTTP library.

## What to build

- Accept `http://127.0.0.1:PORT/path`. Send `GET path HTTP/1.1`, `Host: 127.0.0.1:PORT`, `Connection: close` and a blank line, each ending `\r\n`. A `--head` option sends `HEAD`.
- Skip replies with a status from 100 to 199 and read the next one. Header names ignore case.
- Find the body length by the first rule that fits: none for `HEAD`, 204 or 304; **chunked** if `Transfer-Encoding: chunked`; `Content-Length` bytes; otherwise until the other side closes.
- A chunk is a size in hex (text after `;` is ignored), CRLF, the data, CRLF. Size 0 ends the body, after optional header lines and a blank line.
- Follow 301, 302 and 307 using `Location`, a path or full URL. Follow at most 5; a sixth prints `too many redirects`. Any host but `127.0.0.1` prints `refused host`.
- A bad length or chunk size, or a missing CRLF after chunk data, is `bad response`. An early close is `incomplete`.
- Print `status=N bytes=N` and save the body only if complete.

## Sample server

Write a server on `127.0.0.1`, port 6400, that reads a request, then sends these exact bytes, one byte per write. Keep `/len`, `/chunk` and `/none` open for 30 seconds; close the others. Here `OK` stands for `HTTP/1.1 200 OK\r\n` and `CH` for `Transfer-Encoding: chunked\r\n\r\n`.

```text
/len     OK Content-Length: 5\r\n\r\nhello
/close   OK \r\nbye for now
/chunk   OK CH 4\r\nWiki\r\n5\r\npedia\r\nE\r\n in\r\n\r\nchunks.\r\n0\r\n\r\n
/ext     OK CH A;x=1\r\n0123456789\r\n0\r\nX-Sum: 45\r\n\r\n
/both    OK Content-Length: 3\r\nCH 2\r\nok\r\n0\r\n\r\n
/lower   OK content-length: 4\r\n\r\nabcdEXTRA
/none    HTTP/1.1 204 No Content\r\n\r\n
/early   HTTP/1.1 100 Continue\r\n\r\nOK Content-Length: 2\r\n\r\nhi
/short   OK Content-Length: 10\r\n\r\nabc
/cut     OK CH 5\r\nab
/badsize OK CH Z\r\nab\r\n0\r\n\r\n
/badend  OK CH 2\r\nabc\r\n0\r\n\r\n
/badlen  OK Content-Length: ten\r\n\r\n
```

The spaces after `OK` and `CH` are not sent. Redirects have `Content-Length: 0`: `/r1` is 302 to `/r2`; `/r2` is 301 to the full URL of `/len`; `/loop` is 302 to `/loop`; `/away` is 302 to `http://other.test/`.

## Build and check

1. `/len`, `/close`, `/lower`, `/early` give 200 with 5, 11, 4, 2 bytes. `/none` gives `status=204 bytes=0`, and `--head /len` gives `status=200 bytes=0`. All finish at once.
2. `/chunk`, `/ext`, `/both` give 23, 10 and 2 bytes. The `/chunk` body is `Wikipedia in`, then CRLF CRLF, then `chunks.`
3. `/short`, `/cut`: `incomplete`. `/badsize`, `/badend`, `/badlen`: `bad response`. No file is saved.
4. `/r1` ends with `status=200 bytes=5`. `/loop` prints `too many redirects` after exactly 6 requests. `/away`: `refused host`.

## Hints

- Keep leftover bytes after the headers: the body may already be there.
- Count bytes. Do not split chunk data into lines.

## Extra challenge

Reuse one connection to fetch several paths in order.
