# 32. Bluetooth Sensor Reader

Build an app that reads a room sensor over a simulated Bluetooth connection. It helps someone see a temperature and know whether it can still be trusted.

**Time:** about 13–19 hours

Before you start, you should know bytes, hexadecimal (base 16), asynchronous code (results that arrive later) and how to model states.

## What to build

- Write a fake sensor behind a replaceable connection interface. It can connect, stay silent, fail a retry, send packets and drop.
- **Connect** scans, then connects, or stops after 10 seconds with **Could not connect**. After an unexpected drop, retry 1 second later, then 2 and 4 seconds after each failure; then **Connection lost**. **Disconnect** never retries. With permission denied (a test switch), show why and do not scan.
- A packet is: sequence number (1 byte, 255 wraps to 0), flags (1 byte), temperature (2 bytes, signed, low byte first, hundredths of °C), then humidity % (1 byte) only if flags is `01`.
- Bad packets: flags not `00` or `01`, wrong length, or temperature outside −40.00 to 85.00. Bytes `00 80` are the exception: a valid **No reading**.
- For good packets, d = (new − last sequence) mod 256. 0 is a duplicate; 1–127 is newer, with d−1 missed; 128–255 is old. Only newer packets (and the first) change the screen.
- After 5 seconds without an accepted packet show **No recent data**. Show no values unless connected. A new connection forgets the last sequence. Counters reset only when you press Connect.

## Sample packets

| No. | Bytes |
| :--- | ---: |
| 1 | `FA 00 D0 07` |
| 2 | `FB 00 34 08` |
| 3 | `FB 00 34 08` |
| 4 | `FE 01 98 08 2D` |
| 5 | `FD 00 34 08` |
| 6 | `01 00 0C FE` |
| 7 | `02 00 00 80` |
| 8 | `03 01 D0 07` |
| 9 | `03 02 D0 07` |
| 10 | `03 00 D0` |
| 11 | `03 00 35 21` |
| 12 | `03 00 34 21` |
| 13 | `83 00 D0 07` |
| 14 | `82 00 D0 07` |

## Build and check

1. Decode 1, 2, 4, 6: 20.00, 21.00, 22.00 with 45%, and −5.00 without humidity.
2. Connect and send all packets 1 second apart. Packet 7 shows No reading, 12 shows 85.00, 14 shows 20.00. Totals: 7 accepted, 1 duplicate, 2 old, 4 bad, 130 missed.
3. At 4.9 seconds after packet 14 the value shows; at 5.0, No recent data. Drop: retry after 1 second fails, the next, 2 seconds later, succeeds. Send packet 14 again: accepted (8), missed stays 130.
4. Drop again with all retries failing: attempts at 1, 3 and 7 seconds after the drop, then Connection lost. Try a silent sensor (10 second timeout), Disconnect (no retry) and permission denied.

Use a test clock. No Bluetooth hardware is needed, and no check uses the Bluetooth of your phone, emulator or simulator.

## Hints

- Decode bytes in a function that knows nothing about connections.
- Cancel old timers when the state changes.

## Extra challenge

Serve these packets from a second device, using your platform's Bluetooth permissions and services.
