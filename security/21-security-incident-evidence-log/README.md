# 21. Security Incident Evidence Log

Build a tool that turns scattered alerts into a ranked list of incidents with trustworthy timelines. It helps an on-call person (whoever answers alarms) decide what to inspect first.

**Time:** about 13–18 hours

Before you start, you should know JSON, timestamps, time zones, persistent storage and file hashes (one-way fingerprints).

All events are made up and stay on your computer.

## What to build

- Import JSON Lines (one object per line) without changing source files. Required: `source`, `id`, ISO `time` with zone, `type`, `req` (request ID) and `actor`.
- Known types are `auth_failed`, `access_denied`, `export_started`, `config_changed`, `review_approved`. Reject bad lines.
- `source` plus `id` identifies an event. An identical repeat is a duplicate; different required fields are a conflict. Keep the first.
- Store and export only required fields, with time converted to UTC.
- Per request, `high`: a config change lacks approval by a different actor at or after it, or an export starts 0–600 seconds after a denial. Otherwise `medium`: both failed sign-in and denial. Otherwise `info`.
- List requests by severity, then earliest event, then ID. Order timelines by time, source, then ID.
- Make a hash chain: each entry's SHA-256 covers its fields and the previous hash. Use a vetted library. `verify` finds the first broken entry, and compares the count and final hash with a copy you saved elsewhere.

## Sample files

Columns: ID, time on 2026-05-04, type, request, actor. `source` is the file name except `late`, whose source is `admin`. Times end `Z` unless shown. Add `"detail":"zz-private"` to every line.

```text
auth:  a1 09:00:00 auth_failed R1 mira
       a2 09:00:30 auth_failed R1 mira
       a3 09:05:00 auth_failed R3 dev
       a4 14:40:00+05:30 auth_failed R6 ana
       a1 repeated exactly
app:   p1 09:01:00 access_denied R1 mira
       p2 09:06:00 access_denied R4 noor
       p3 09:16:00 export_started R4 noor
       p4 09:07:00 access_denied R5 bo
       p5 09:17:01 export_started R5 bo
       p6 09:12:00 export_started R6 ana
       p7 "nine" access_denied R9 ana
admin: m1 09:02:00 config_changed R2 dev
       m3 09:04:00 config_changed R7 noor
       m4 09:08:00 review_approved R7 noor
       m5 08:59:00 review_approved R8 mira
       m6 09:12:00 config_changed R8 dev
       m7 09:13:00 delete_all R9 dev
late:  m2 09:03:00 review_approved R2 noor
       m2 09:03:00 review_approved R2 mira
```

## Build and check

1. Import auth, app and admin: 15 accepted, 1 duplicate, 2 rejected.
2. Rank requests: high R8, R2, R7, R4; medium R1; info R3, R5, R6.
3. Import late: 1 accepted, 1 conflict. R2 becomes info. Import all four again: 0 accepted, 17 duplicates, 2 rejected, 1 conflict.
4. Export 16 events; the first is m5, and m6 precedes p6. No stored or exported data contains `zz-private`. Save the count and final hash. On separate copies, change entry 3's actor (`verify` names entry 3), then remove the last entry (the saved values do not match).

## Hints

- Recalculate severity from stored events after every import.
- Give each entry one exact text form before hashing.

## Extra challenge

Add analyst notes in a separate store that never alters evidence or severity.
