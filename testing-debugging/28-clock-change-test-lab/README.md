# 28. Clock Change Test Lab

Build and test a reminder timer that survives clock changes, when some local times are skipped and others happen twice. It helps apps that promise "every day at 02:30".

**Time:** about 9–13 hours

Before you start, you should know how to turn dates and times into minute counts, UTC (the reference clock that never jumps) and unit tests.

## What to build

- Use only the made-up zone table below, not your system's time zones. An offset is local time minus UTC. A new offset applies from its change instant onward.
- `toLocal(zone, utc)` returns one local time. `toUtc(zone, local)` returns zero, one or two UTC instants, earliest first.
- A daily reminder runs once per local date. For a skipped time, run at the change instant. For a repeated time, run at the earlier instant.
- `duration(zone, start, end)` returns real elapsed time between local times. A skipped input is `no such time`; a repeated one means the earlier instant.

## Sample zone rules

All dates are in 2030. Changes are given in UTC.

| Zone | Offset before first change | First change | Second change |
| :--- | ---: | ---: | ---: |
| North | +01:00 | 31 Mar 01:00 to +02:00 | 27 Oct 01:00 to +01:00 |
| Isle | +11:00 | 6 Apr 15:00 to +10:30 | 5 Oct 15:30 to +11:00 |

## Build and check

1. North, local to UTC (day.month): 31.3 01:30 gives 31.3 00:30. 31.3 01:59 gives 00:59. 02:00 and 02:59 give nothing. 03:00 gives 01:00. 27.10 01:59 gives 26.10 23:59. 27.10 02:00 gives 00:00 and 01:00. 03:00 gives 02:00 only.
2. Isle: 7.4 01:30 gives 6.4 14:30 and 15:00. 7.4 02:00 gives 6.4 15:30 only. 6.10 02:00 and 02:29 give nothing. 6.10 02:30 gives 5.10 15:30.
3. Reminders: North at 02:30 on 30.3, 31.3, 1.4 runs at 30.3 01:30, 31.3 01:00, 1.4 00:30. On 26.10 to 28.10: 26.10 00:30, 27.10 00:30, 28.10 01:30. Isle at 02:15 on 5.10 to 7.10: 4.10 15:45, 5.10 15:30, 6.10 15:15.
4. `duration` from 01:00 to 04:00 is 3 hours on a normal day, 2 on 31.3 North, 4 on 27.10 North, and 2 hours 30 minutes on 6.10 Isle. Then test every local minute of 2030. North has 60 with no instant and 60 with two; Isle has 30 and 30. Also check that every result of `toUtc` converts back to the same local time.

## Hints

- Try each offset the zone uses, and keep an answer only if that offset was active then.
- Write tests just before, at and after every change.

## Extra challenge

Add a weekly meeting shared between North and Isle, and list its Isle local time for each week of 2030.

## Check your findings

| Shortcut | Right | Wrong |
| :--- | ---: | ---: |
| Read local time as UTC to pick the offset (31.3 01:30) | 31.3 00:30 | 30.3 23:30 |
| Next reminder is 24 hours after 30.3 01:30 | 31.3 01:00 | 31.3 01:30 |
| Assume every change is one hour (Isle) | 30 skipped minutes | 60 |
| Always return one instant | 0 or 2 | 1 |
