# 09. File Transfer over TCP

Build a sender and receiver that move a file, show progress, resume after a break and prove the copy is exact.

**Time:** about 12–16 hours

Before you start, you should know TCP sockets, binary files and reading a stream in pieces (project 04). Use your language's SHA-256 function.

## What to build

A **hash** is a short fingerprint of a file; here SHA-256, written in hex. The protocol on `127.0.0.1` is:

1. Sender: `PUT name size hash\n`.
2. Receiver: `HAVE offset\n` or `ERR reason\n`.
3. Sender: the raw bytes from that offset to the end.
4. Receiver: `OK\n` or `BAD checksum\n`.

- Names are 1–64 letters, digits, `.`, `_` or `-`, not starting with `.`. Sizes are 0 to 10,000,000. Errors, checked in this order: `name`, `size`, `busy` (that name is uploading now), `exists`.
- Unfinished data goes to `name.part`, with its size and hash saved beside it. A break or restart keeps both.
- If a part matches size and hash, `HAVE` its length. Otherwise discard it and `HAVE 0`.
- After all bytes arrive, check the hash. If right, rename to `name`. If wrong, delete the part and reply `BAD checksum`.
- A finished `name` with the same hash gets `HAVE size`, then `OK`. With a different hash it gets `ERR exists`.
- The sender prints each multiple of 10% above its starting percentage (rounded down) as it reaches it. An empty file prints none. On a break it prints `connection lost`.
- A test option `--cut-after N` makes the receiver save N file bytes of a connection, then close.

## Sample files

| File | Content |
| :--- | ---: |
| `empty.txt` | no bytes |
| `abc.txt` | `abc` |
| `big.bin` | 1,000,000 bytes; byte i is `(7×i + floor(i÷256)) mod 256` |
| `twin.bin` | like `big.bin`, with the lowest bit of byte 500000 flipped |

## Build and check

1. Upload `empty.txt` and `abc.txt`: both `HAVE 0`, `OK`. Their hashes begin `e3b0c442` and `ba7816bf`.
2. With `--cut-after 400000`, send `big.bin`: a 400000-byte part remains. Restart without it and resend: `HAVE 400000`, progress 50 to 100, `OK`, identical files. Send again: `HAVE 1000000`, no data, `OK`. Sending `twin.bin` under the name `big.bin`: `ERR exists`.
3. Cut `big.bin`, sent as `c.bin`, at 400000 twice: the third try starts at 800000 and prints 90, 100. Cut it as `d.bin` at 250000, then send `twin.bin` as `d.bin`: `HAVE 0`. Cut as `e.bin` at 100000, change byte 0 of the part by hand, resend: `BAD checksum`. Once more: `HAVE 0`, `OK`.
4. `../x`, `.hidden` and `a/b` give `ERR name`; size 10000001 gives `ERR size`. Connect a test sender that sends a header for `f.bin` and waits: a second upload of `f.bin` gets `ERR busy`, while `g.bin` succeeds.

## Hints

- Read only the bytes still expected.
- Hash large files in blocks.

## Extra challenge

Send a file in four pieces over four connections and join them safely.
