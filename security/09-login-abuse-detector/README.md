# 09. Login Abuse Detector

Build a login service that spots and slows password guessing. It helps a site owner protect accounts without blocking everyone.

**Time:** about 16–22 hours

Before you start, you should know password hashing, time windows, persistent storage and how to handle simultaneous requests safely.

Test only your own app, listening only on your computer.

## What to build

- `POST /login` takes `name` and `password`: `200` if right, `401` if wrong or unknown.
- In test mode, headers `X-Test-Source` and `X-Test-Time` (seconds) supply the source and clock.
- A failure counts while its age is below 600 seconds. Success clears failures for that same name and source only.
- On the fifth failure for one name and source, block that pair. On failures against four different names from one source, block that source.
- The triggering attempt gets `401`. Blocks last 900 seconds. Blocked attempts get `429` with `Retry-After` seconds left, and neither check passwords nor add failures. A block ends exactly at its end time.
- Three sources failing for one name create a `many-sources` alert, without blocking; repeat it no sooner than 600 seconds later.
- `GET /alerts` returns `200` with each alert's type, time, and name, source or both. Creating a block also adds a `pair-block` or `source-block` alert.
- Failures, alerts and blocks survive restart. Never log passwords.

## Sample events

Accounts: mira, dev, noor, ana, each with a different made-up password. Each entry is `time source name result`; send a correct password for `yes`, wrong for `no`.

```text
0 A mira no; 60 A mira no; 120 A mira no; 180 A mira no; 240 A mira no
300 A mira yes; 310 B mira yes; 400 B mira no; 420 C mira no
500 D dev no; 510 D noor no; 520 D ana no; 530 D ghost no
540 D mira yes; 550 A dev yes
1139 A mira yes; 1140 A mira yes; 1430 D mira yes
2000 C dev no; 2100 C dev no; 2200 C dev no; 2300 C dev no
2600 C dev no; 2610 C dev yes
```

## Build and check

1. Build ordinary login without limits. Twenty wrong mira passwords all get `401`, then the right one gets `200`.
2. Reset and add blocking. Replay through time 550. At 300 expect `429`, retry 840; at 540, retry 890. Both other `yes` events get `200`; all `no` events get `401`.
3. Add alerts, reset, and replay everything. At 1139 expect `429`, retry 1. At 1140, 1430 and 2610 expect `200`. All five final failures get `401`. There are exactly three alerts: pair-block at 240, many-sources at 420, source-block at 530.
4. At time 3000, send 20 wrong noor requests from E together: five `401`, fifteen `429`, one new alert. Restart. A correct request at 3001 gets `429`, retry 899.

## Hints

- Decide whether a time is inside a window before counting it.
- Make checking blocks, verifying, and recording one protected action for each source.

## Extra challenge

Write a labelled event set of normal mistakes and abuse, then measure false alarms for different limits.
