# 11. Weekly Summary Scheduler

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Run saved jobs at the right local time and recover missed runs.

## Sample setup

Schedule a summary for Monday 09:00 in a named time zone. Use a clock you can move.

## Build and check

1. Start before the scheduled time and advance the clock. Check that one summary runs.
2. Stop the scheduler before the next run and restart late. Perform one missed run without repeating the earlier one.
3. Move the clock across a date when local offsets change. Check that the next run is still at 09:00 local time.

## Hints

- Store each planned run with a time and a stable ID.

## Extra challenge

Add a pause setting with an explicit rule for missed runs.
