# 17. WebSocket Server by Hand

Build a WebSocket server (two-way messaging that starts as a web request) using plain TCP sockets. It returns every message it receives, and shows what chat and live dashboards rely on.

**Time:** about 12–17 hours

Before you start, you should know TCP sockets, HTTP headers, hexadecimal bytes and XOR. Use libraries for SHA-1 and Base64, but none for WebSocket.

## What to build

- Accept an HTTP `GET` with `Upgrade: websocket`, a `Connection` list containing `Upgrade`, version 13 and a key that decodes to 16 bytes. Reply `101` with `Sec-WebSocket-Accept`: Base64 of SHA-1 of the key joined with `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`.
- Another version gets `426` with `Sec-WebSocket-Version: 13`. Other faults get `400`.
- A frame (one piece of data) has a final flag, a type, a length and a payload. Client payloads are masked: XOR-ed with a repeating 4-byte key.
- Lengths up to 125 fit in the second byte. `126` means 2 more bytes follow, `127` means 8. Send the shortest form, unmasked.
- A message may be split into fragments. Return it whole, in one frame of the same type. Answer a ping with a pong at once, even between fragments. Ignore pongs.
- On close, echo its code and end TCP.
- On a fault, send close with a code, then end TCP: `1002` for unmasked frames, reserved bits or types, wrong fragment order, long or split control frames (ping, pong, close), or a 1-byte close payload; `1007` for text that is not valid UTF-8; `1009` for messages over 1 MiB.

## Sample frames

Key `dGhlIHNhbXBsZSBub25jZQ==` must give `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`. Send each group on a new connection.

```text
A  81 85 37 fa 21 3d 7f 9f 4d 51 58
B  01 83 37 fa 21 3d 7f 9f 4d
   89 85 37 fa 21 3d 7f 9f 4d 51 58
   80 82 37 fa 21 3d 5b 95
C  01 81 37 fa 21 3d f4
   80 81 37 fa 21 3d 9e
D  88 82 37 fa 21 3d 34 12
E  81 05 48 65 6c 6c 6f
F  81 81 37 fa 21 3d c8
G  09 80 37 fa 21 3d
H  80 80 37 fa 21 3d
```

## Build and check

1. Do the handshake. The sample key gives the sample answer. Version 8 gets `426`; a missing key gets `400`.
2. Read and write frames. A returns `81 05 48 65 6c 6c 6f`, also when sent one byte at a time. Sent twice in one write, it returns two replies.
3. Add fragments and control frames. B returns `8a 05 48 65 6c 6c 6f` first, then `81 05 48 65 6c 6c 6f`. C returns `81 02 c3 a9`. D returns `88 02 03 e8`.
4. Add limits. E, G and H return `88 02 03 ea`; F returns `88 02 03 ef`. Binary messages of 125, 126, 65535 and 65536 bytes return with headers `82 7d`, `82 7e 00 7e`, `82 7e ff ff` and `82 7f 00 00 00 00 00 01 00 00`. A declared length of 1048577 returns `88 02 03 f1` before the payload arrives. Finally, connect from a web browser and get one message back.

## Hints

- Write "read exactly N bytes" first.
- Check UTF-8 on the whole message: one character may span two fragments.
- Closing with unread data can lose your close frame. Stop sending, then read and discard first.

## Extra challenge

Turn it into a broadcast server where one slow client does not delay the rest.
