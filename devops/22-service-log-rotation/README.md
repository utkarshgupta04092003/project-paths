# 22. Service Log Rotation

Build a small logging service that keeps its log files from filling the disk. It helps whoever runs a service keep the recent history without losing or repeating lines.

**Time:** about 7–11 hours

Before you start, you should know how to write a small web server, write and rename files, and handle several requests at once.

## What to build

- The service takes one line per request and appends it to `app.log`. It replies only after the line is written. Do not use a ready-made rotation library or tool.
- The limit is 100 bytes, counting newlines. If `app.log` is not empty and the new line would take it over 100, rotate first. Exactly 100 fits. A longer line goes alone into an empty file.
- Rotate (close the current file and start a new one) in three actions: (1) if `app.log.1` exists, delete `app.log.2`; (2) if `app.log.1` exists, rename it to `app.log.2`; (3) rename `app.log` to `app.log.1`. Then open a new, empty `app.log`.
- A `rotate` request rotates a running service at once. It does nothing if `app.log` is empty.
- Lines arriving together stay whole and are never split between files.
- After a restart, the service continues the existing `app.log`.
- A test switch `crash-after N` kills the process right after action N of the next rotation.

## Sample lines

Line `NN` is its two-digit number, then `x` characters, then a newline, with the total size below.

| Line | Size in bytes |
| :--- | ---: |
| 01 | 40 |
| 02, 03 | 30 each |
| 04 | 10 |
| 05 | 50 |
| 06 | 40 |
| 07, 08 | 60 each |
| 09 | 40 |
| 10 | 130 |
| 11 | 10 |
| 12 | 20 |
| 13 | 30 |
| 14 | 40 |
| 15, 16, 17, 18, 19 | 25 each |
| 20 | 15 |

## Build and check

1. Start with no files and send lines 01–06 in order. `app.log` holds 04, 05, 06 (100 bytes), `app.log.1` holds 01, 02, 03 (100 bytes), and there is no `app.log.2`.
2. Send 07–11. `app.log` holds 11, `app.log.1` holds only 10 (130 bytes), and `app.log.2` holds 08 and 09.
3. Send 12–20. The files, newest first, hold 19–20 (40 bytes), 15–18 and 11–14. Lines 11–20 each appear once. Restart and send line `21` of 60 bytes: `app.log` is now 100 bytes. Send `rotate` twice: `app.log` is empty, `app.log.1` holds 19, 20, 21, and `app.log.2` holds 15–18.
4. Delete the files, send 01–14, set `crash-after 1` and send 15. Restart and send 15 again: `app.log.2` holds only 10 and `app.log.1` holds 11–14. Send 16–20: the three files are as after line 20 in step 3. Repeat all this with 2 and with 3. Then, from no files, send 100 lines of 20 bytes all at once, each starting with its own three-digit number. The three files hold 5 whole lines each, with 15 different numbers.

## Hints

- After a crash, which files exist? Your rotation must cope with every such state.
- Who is allowed to write while a rename is happening?

## Extra challenge

Compress `app.log.2`, and make a crash during compression lose nothing.
