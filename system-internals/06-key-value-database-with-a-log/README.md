# 06. Key-Value Database with a Log

Build a database that saves every change at the end of a log file and recovers after damage. It helps small programs keep data safely.

**Time:** about 18–24 hours

Before you start, you should know how to work with binary files, seek to a position, and rename a file.

## What to build

- Commands: `SET key value` prints `OK`; `GET key` prints the value or `(nil)`; `DEL key` prints `DELETED` or `(nil)`; `COMPACT` prints `OK`. Keys have no spaces; a value is the rest of the line.
- Each record is: type (1 byte: 1 set, 2 delete), key length (2 bytes), value length (4), key, value, checksum (4). The checksum is the sum of all earlier bytes in that record, modulo 2^32. Numbers are big-endian (largest part first).
- Force each record to disk before replying. A missing-key `DEL` writes nothing.
- Keep only keys and file positions in memory, not values.
- At startup, stop at the first incomplete or bad record, cut the file there, and print `recovered N records, dropped B bytes`.
- `COMPACT` writes only current values, oldest write first, to a temporary file, then renames it over the log. Startup removes a leftover temporary file.

## Sample commands

```text
SET city Oslo
SET pet cat
SET city Lima
DEL pet
SET note hello world
```

The first record is:

```text
01 00 04 00 00 00 04 63 69 74 79 4F 73 6C 6F 00 00 03 5F
```

## Build and check

1. Run the sample. The log is 95 bytes and starts with the record above. `city` is `Lima`, `pet` is `(nil)`, and `note` is `hello world`.
2. Restart: 5 records recovered, 0 bytes dropped, same answers. Save a copy of this log.
3. Cut 3 bytes from the end. Startup reports 4 records and 23 bytes dropped; `note` is `(nil)`. Restore the copy. Change the byte at offset 26 (counting from 0): 1 record, 76 bytes dropped, and `city` is `Oslo`.
4. Restore the copy. Add a test switch that exits just before the compact rename. After restart there are 5 records and no temporary file. Run `COMPACT` normally: 45 bytes, same answers. Then, with an empty log, for i from 1 to 10000, set key `k` plus `i mod 100` (two digits) to `i` (six digits). The log is 200,000 bytes; after `COMPACT`, 2,000. `k00` is `010000` and `k07` is `009907`.

## Hints

- Check that lengths fit in the remaining file before reading.
- Your recovery code can also build the position map.

## Extra challenge

Split the log into numbered files and compact old ones while new writes continue.
