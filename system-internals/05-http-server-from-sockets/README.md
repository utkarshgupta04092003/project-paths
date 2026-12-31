# 05. HTTP Server from Sockets

Build a web server on plain TCP sockets (network connections that carry bytes). It helps you see what web frameworks do for you.

**Time:** about 16–22 hours

Before you start, you should know how to open a socket, handle several connections, and read files. Use no HTTP library.

## What to build

- Speak a small part of HTTP/1.1. Lines end with CRLF, and a blank line ends the headers. Every response has a status line, `Content-Length`, and a body if needed.
- `GET` and `HEAD` serve files from `public`; `/` means `index.html`. `HEAD` sends no body. `.html` is `text/html`, `.txt` is `text/plain`.
- `POST /echo` returns `200` and the request body. Return `404` for a missing file or any path with a `..` part, after decoding `%XX`. Return `405` with `Allow: POST` for other methods on `/echo`, and `Allow: GET, HEAD` elsewhere.
- Return `400` for a bad request line or version, missing `Host`, headers over 8192 bytes, or a `POST` without a numeric `Content-Length`. A length over 1,048,576 gets `413`.
- Connections stay open for more requests. Close after `400`, `413`, `408`, or a request with `Connection: close`. Read a request's body before answering `404` or `405`.
- An adjustable timeout limits waiting. A half-sent request gets `408`; an idle connection just closes. One slow client must not block others.

## Sample files

Create these with a program, so no extra bytes appear. `\n` is a line feed.

| File | Exact content |
| :--- | ---: |
| `public/index.html` | `<h1>Hello</h1>` |
| `public/notes.txt` | `line one\nline two\n` |
| `secret.txt` | `TOP` |

Write a test client that sends exact bytes. Many ready-made clients silently rewrite `..`.

## Build and check

1. `GET /` gives `200`, length 14. `GET /notes.txt` gives `200`, `text/plain`, length 18. `HEAD /notes.txt` gives the same headers and no body.
2. `/none`, `/../secret.txt`, and `/%2e%2e/secret.txt` give `404`. `DELETE /notes.txt` and `GET /echo` give `405` with the right `Allow`. Omit `Host`, or send `GET /` without a version: `400`.
3. Send `POST /echo` with `Content-Length: 5` and body `hello`: get `hello`. Send it one byte at a time: same result. Send `GET /` and `GET /notes.txt` (the second with `Connection: close`) in one write: two responses in order, then close. `Content-Length: 2000000` gives `413`.
4. Set the timeout to 2 seconds. Send only `GET / HT` and stop. Meanwhile, another client gets `200` at once. The first gets `408` after about 2 seconds. Then 50 clients at once all get the 14-byte page.

## Hints

- One read may hold half a request or more than one. Keep a buffer.
- Find the end of the headers first, then count body bytes.

## Extra challenge

Support `Range: bytes=A-B` with `206` responses.
