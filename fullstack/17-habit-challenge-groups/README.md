# 17. Habit Challenge Groups

Build a group habit tracker where members check in once a day and see each other's progress. It helps friends keep a shared challenge honest and visible.

**Time:** about 20–28 hours

Before you start, you should know how to save related records, block duplicates, and convert UTC (the world's standard time) to a local time.

## What to build

- A group has a challenge name, start date, length in days, members, and one time zone. Days begin and end at midnight in that zone, whatever the member's device says.
- A member can check in for the current day only. The server chooses the date. A request naming another date, or arriving outside the challenge, is refused.
- Keep one check-in per member per day, even if it is sent twice or from two places together.
- Show each day as **Done**, **Missed** (ended without a check-in), **Open** (today), or **Upcoming**.
- A streak is the number of Done days in a row, ending today if Done, otherwise yesterday. After the challenge, count back from its last day.
- Only members can see the group or check in.
- Tests can set the server's clock. Check-ins stay after a reload or restart.

Use simple test accounts for Asha, Ben, and Chen.

## Sample challenge

| Setting | Value |
| :--- | ---: |
| Name | Read for ten days |
| Members | Asha, Ben |
| First day | 2027-09-01 |
| Last day | 2027-09-10 |
| Time zone | UTC+05:30 |

## Build and check

Give each person their own browser session (a window with a separate sign-in). Times below are UTC.

1. Set the clock to 2027-09-01 12:00. Asha and Ben check in. Asha sends hers twice more, at the same moment. She has one Done day and streak 1. From Chen's session, send a check-in straight to the server (skipping the page). It is refused.
2. At 2027-09-01 18:29 it is still 1 September for the group. At 18:30 it is 2 September: day 1 stays Done, day 2 is Open, and both streaks are 1. Asha checks in and has streak 2. Restart the server and check again.
3. At 2027-09-02 19:00 it is 3 September. Ben's day 2 is Missed and his streak is 0. Asha's is 2. From Ben's session, send a check-in dated 2027-09-02 straight to the server. It is refused. He checks in normally: streak 1, two Done days.
4. At 2027-09-04 19:00, Asha checks in for 5 September: streak 1, three Done days. At 2027-09-10 19:00 the challenge is over, and a check-in is refused. Asha has 3 Done, 7 Missed, streak 0. Ben has 2 Done, 8 Missed, streak 0.

## Hints

- Save the group's local date with each check-in.
- Missed days need no saved record if you can work them out.

## Extra challenge

Let each group choose its own time zone, including one that changes its clocks in summer.
