# 14. Site Time Report

Build an extension that shows how long you spend on each website per day. It helps people see where their study time goes, and the data never leaves the browser.

**Time:** about 12–16 hours

Before you start, you should know extension events, background scripts, browser storage and dates.

## What to build

- Count time only while a window has focus, the user is active and the active tab is `http` or `https`. A site is the host name without port or leading `www.`.
- The browser may stop the background script at any time. Save what is being counted. While running, also record a `tick` every minute.
- Each record or event adds the time since the previous one to whatever was being counted, then applies its change. If that gap is over 120 seconds, add nothing: the browser was probably closed or asleep.
- `idle` and `locked` stop counting until `active`. Firefox never reports `locked`. Split time at midnight.
- A report page lists each day's sites, longest first, ties by name, with a day total and a Clear button.
- A replay box runs the same counting code on a typed log, without touching live data.
- Permissions: `tabs` (read the active tab's address; Chromium browsers warn about browsing history), `idle` (notice absence), `alarms` (ticks) and `storage`.

## Sample log

At the start: no tab, no focus, user active. D1 and D2 are two days in a row.

```text
D1 23:55:00 focus yes
D1 23:55:00 tab http://www.notes.test/a
D1 23:56:00 tick
D1 23:56:30 tab http://notes.test:8000/b
D1 23:57:10 tab http://docs.test/x
D1 23:58:00 tick
D1 23:59:00 tick
D1 23:59:40 tab http://mail.test/
D2 00:00:20 tick
D2 00:01:00 idle
D2 00:02:00 tick
D2 00:03:00 active
D2 00:04:00 tick
D2 00:04:30 focus no
D2 00:05:30 tick
D2 00:06:00 focus yes
D2 00:08:00 tick
D2 00:11:00 tick
D2 00:11:20 tab chrome://extensions
D2 00:12:20 tab http://docs.test/y
D2 00:12:50 locked
D2 00:13:00 tab http://notes.test/
D2 00:13:30 active
D2 00:13:50 tab http://notes.test/
D2 00:14:00 focus no
```

## Build and check

Times are minutes:seconds.

1. Replay through `D1 23:59:40`: D1 shows docs.test 2:30, then notes.test 2:10.
2. Replay through `D2 00:04:30`: D1 adds mail.test 0:20. D2 shows mail.test 2:30.
3. Replay the whole log. D1: docs.test 2:30, notes.test 2:10, mail.test 0:20, total 5:00. D2: mail.test 4:50, docs.test 0:30, notes.test 0:30, total 5:50.
4. Copy `<!doctype html><title>Time test</title><p>Reading</p>` into `a.html` and serve it. Clear, view it for 3 minutes (move the mouse often), then switch to another program. The `localhost` total is between 2:50 and 3:10, even if the background script stopped meanwhile. Closing a Chromium browser for 5 minutes adds no closed time. The manifest lists exactly the four permissions.

## Hints

- Write the counting as a function: saved state and one event in, new state out.
- Events can arrive close together. Handle them one at a time, or saves may overwrite each other.

## Extra challenge

Add a daily limit per site and show a badge when it is passed.
