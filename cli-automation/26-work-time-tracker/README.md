# 26. Work Time Tracker

Build a terminal tool that records what you work on and for how long, then reports the totals. It helps freelancers and students account for their time.

**Time:** about 7–10 hours

Before you start, you should know how to work with dates and minutes, and save data as JSON (a text data format).

## What to build

- Commands: `start P --at T`, `stop --at T`, `switch P --at T` (stop and start at one moment), `add P FROM TO`, `delete ID`, `status --now T` and `report FIRST LAST --now T [--round N]`, each with `--file PATH`.
- Times look like `2030-03-04T09:00`, all in one time zone with no clock changes. `FIRST` and `LAST` are dates, both included.
- An entry covers its start up to, not including, its end, so entries may touch. A running entry has no end. No two may overlap: print `overlaps #ID` (the lowest).
- Only one entry runs: `already running: P`. `stop` or `switch` may print `not running`. Every end must be later than its start: `end not after start`.
- IDs count from 1 and are never reused. A refused command changes nothing and uses no ID.
- Reports split entries at midnight and count a running entry up to `--now`. Print each project as `P H:MM`, most time first, ties by name, then `total H:MM`.
- `--round N` first rounds each project's minutes on each day up to a multiple of `N`, then adds the days.
- The file survives restarts and is replaced safely. Exit with 0 on success, 1 for refusal, 2 for bad usage, 3 for a damaged file, left as it is.

## Sample commands

Run in this order with a new file. `4T` and `5T` are short for `2030-03-04T` and `2030-03-05T`.

```text
 1  start study --at 4T09:00
 2  start writing --at 4T09:10
 3  stop --at 4T09:20
 4  stop --at 4T09:25
 5  start writing --at 4T09:30
 6  stop --at 4T10:00
 7  add admin 4T10:00 4T10:10
 8  add admin 4T09:15 4T09:40
 9  start study --at 4T10:05
10  start study --at 4T23:50
11  switch writing --at 5T00:20
12  stop --at 5T00:20
13  stop --at 5T00:27
14  add study 5T09:00 5T09:47
15  add study 5T08:00 5T08:00
16  add writing 5T14:00 5T14:08
17  start admin --at 5T16:00
18  add study 5T17:00 5T18:00
```

## Build and check

1. Commands 1–7 leave entries #1–#3. Command 2 prints `already running: study`; command 4 prints `not running`.
2. The other refusals are: 8 `overlaps #1`, 9 `overlaps #3`, 12 and 15 `end not after start`, 18 `overlaps #8`. Eight entries exist. `status --now 5T16:30` shows `admin`, running 30 minutes.
3. With `--now 5T16:30`, report both days:

   ```text
   study 1:37
   writing 0:45
   admin 0:40
   total 3:02
   ```

   The 4th alone gives `study 0:30`, `writing 0:30`, `admin 0:10`, total `1:10`.
4. With `--round 15`, both days give `study 1:45`, `admin 0:45`, `writing 0:45`, total `3:15`. Delete #8: the plain total is `2:32`. Add any free slot: it gets ID 9. Damage the file: exit code 3.

## Hints

- Treat a running entry's end as "later than everything".
- Never read the real clock inside the report; pass `--now` in.

## Extra challenge

Export the report as CSV with one row per day and project.
