# 21. Local Peer File Swap

Build programs that download one file in pieces from several peers (other copies of your program), and refuse damaged data. This is the idea behind sharing large files without one central server.

**Time:** about 13–19 hours

Before you start, you should know TCP sockets, binary files, hashes (short fingerprints of data) and sending messages with a length in front.

## What to build

- A manifest lists the file name, size, piece size and SHA-256 hash of each piece. Reject names containing path separators.
- Each peer on 127.0.0.1 tells which pieces it has and sends one on request. Asking for a piece it lacks gets an error.
- The downloader asks for one piece at a time. It picks the missing piece held by the fewest usable peers; ties go to the lowest number.
- It asks the holder that has given it the fewest good pieces in this run; ties go to the lowest peer number.
- A piece with a wrong length or hash is discarded, and its sender is banned for this run. Earlier good pieces stay. A peer that disconnects is no longer used.
- Write good pieces into a partial file. On restart, hash it again and keep only correct pieces. Give the file its final name only when all pieces are correct.
- If no usable peer has any missing piece, stop and list what is missing.

## Sample swarm

The file has 10,000 bytes. Byte `i` is `(7 × i + floor(i / 256)) mod 256`. Pieces are 1024 bytes, numbered 0–9; the last has 784.

| Peer | Pieces | Fault |
| :--- | ---: | ---: |
| 1 | 0, 1, 2, 3, 4, 5 | none |
| 2 | 0, 2, 4, 6, 8 | flips the first byte of piece 4 |
| 3 | 1, 2, 6, 7, 9 | none |

Make the manifest from the undamaged file.

## Build and check

1. Create the manifest and serve one piece: 10 hashes. From peer 2, pieces 0 and 2 pass their hash and piece 4 fails.
2. Download from all three. The requests are 3, 5, 7, 8, 9, 0, 1, 4, 4, 6, 2. The first request for 4 goes to peer 2, which is then banned. Peers 1, 2 and 3 supply 4, 2 and 4 good pieces. The result is identical to the original.
3. Start again with an empty folder and stop after piece 9 is saved. Change one byte of piece 5 in the partial file, then restart. Four pieces are kept (3, 7, 8, 9). Requests are 5, 0, 1, 4, 6, 2, sent to peers 1, 2, 3, 1, 2, 3. Nobody is banned.
4. Start with an empty folder and only peers 2 and 3. Pieces 0, 1, 2, 6, 7 and 9 are kept, and 3, 4, 5 and 8 are reported missing. No final file appears. Then run all three and repeat: it completes without downloading those six again.

## Hints

- Work out availability again before every request.
- Add a test setting that stops the downloader after a chosen number of pieces.

## Extra challenge

Keep one request open to every peer at once. Make sure no piece is accepted twice.
