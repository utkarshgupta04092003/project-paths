# 11. Weekly Summary Scheduler

Build an API that runs saved weekly jobs at the right local time and recovers missed runs. It helps a club organiser get a summary every week, even after the server was off.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, save records, and use a time zone library. A zone name such as `Europe/London` includes summer clock changes.

## What to build

- `POST /jobs` takes `name`, `timeZone`, `weekday` (such as `monday`) and `time` (`HH:MM`, 24-hour). Return `201` with `id` and `nextRunAt`, the first matching local time after now, written in UTC. Return `400` for a blank name, unknown zone or weekday, or invalid time.
- `GET /jobs/{id}` returns `200` with the job. `GET /jobs/{id}/runs` returns `200` with its runs, oldest first. Each run has `scheduledFor` and `skipped`. Both paths return `404` for an unknown job. A run record stands for the summary; nothing is sent.
- A job is due when the time reaches `nextRunAt`. If one or more times are due, make only one run, for the latest of them. `skipped` is the number of older times passed over. Then move `nextRunAt` to the next future time.
- Never make two runs for the same job and time, even when checks happen together.
- If a local time does not exist on a clock-change day, move it forward by the size of the gap. If it happens twice, use the first.
- `PUT /test/clock` takes `now`, holds the time there, checks all due jobs, then returns `200` with `ran`, the new runs. In test mode, check jobs only through this request.
- Keep jobs and runs after a restart.

## Sample jobs

| Name | timeZone | weekday | time |
| :--- | ---: | ---: | ---: |
| London summary | `Europe/London` | `monday` | `09:00` |
| Kolkata summary | `Asia/Kolkata` | `monday` | `09:00` |

London moves its clocks forward on 28 March 2027. Kolkata is always 5 hours 30 minutes ahead of UTC.

## Build and check

All times below are in 2027 and in UTC.

1. Create jobs. Set the clock to `2027-03-15T08:00:00Z` and create both. London's `nextRunAt` is 15 March 09:00. Kolkata's is 22 March 03:30, because Monday 09:00 there has passed. Zone `Mars/Base` and time `25:00` each return `400`.
2. Run on time. Set the clock to 15 March 08:59:59: `ran` is empty. Set 09:00:00: London runs once, and its next time is 22 March 09:00. Set 09:00:00 again: nothing runs.
3. Recover. Stop the server, restart it, and set 30 March 12:00. Each job gets one run with `skipped` 1. London's is for 29 March **08:00**, and Kolkata's is for 29 March 03:30. Next times are 5 April 08:00 and 5 April 03:30.
4. Check together. Send 10 requests at once that set 5 April 08:00. Across all replies, each job runs exactly once. London now has 3 runs and Kolkata has 2. London's next time is 12 April 08:00.

## Hints

- Find the next local date and time, then convert it. Adding 168 hours is not enough.
- Can storage refuse a second run for the same job and time?

## Extra challenge

Add pause and resume. Decide what happens to times missed while a job was paused.
