# 31. Building Maintenance Scheduler

Build a scheduler where a coordinator gives repair jobs to workers. It helps a school see what is still open and what has happened in each room.

**Time:** about 18–24 hours

Before you start, you should know how to save related records, check a user's role on the server, and compare time ranges.

## What to build

- The coordinator creates jobs with a room and a description. A job gets the next ID (J1, J2, and so on) and starts as **Unscheduled**.
- The coordinator schedules a job with a worker, date, start time, and later end time. It becomes **Scheduled**. A Scheduled job can be moved.
- One worker's jobs cannot overlap (share any minutes). One job may start when another ends. A clashing request is rejected and changes nothing.
- Only the assigned worker can change a job from Scheduled to **In progress**, then to **Done**. Jobs that are In progress or Done cannot be moved.
- Each worker sees their own calendar. The coordinator sees open work (every job not Done), ordered by date, start time, then job ID. Unscheduled jobs come last.
- Each room has a history of its jobs, oldest event first: created, scheduled, moved (old and new details), started, and done.
- The server enforces these rules, even for simultaneous requests. Jobs and history stay after a reload or restart.

Use test accounts Priya (coordinator), Tomas, and Imani (workers).

## Sample jobs

The first plan is for 2027-04-05.

| Job | Room | Problem | Worker | Time |
| :--- | ---: | ---: | ---: | ---: |
| J1 | Room 101 | Leaking tap | Tomas | 09:00–11:00 |
| J2 | Room 102 | Broken blind | Tomas | 11:00–12:00 |
| J3 | Lab 1 | Flickering light | Imani | 09:00–10:00 |
| J4 | Room 101 | Stuck door | none yet | none yet |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. As Priya, create all four jobs, then schedule J1, J2, and J3. Scheduling J4 for Tomas, 10:00–11:30, is rejected. Tomas sees J1 and J2. Imani sees J3. Open work reads J1, J3, J2, J4.
2. Move J1 to Imani on 2027-04-06, 09:00–11:00. Tomas now sees only J2, and Imani sees J3 and J1. Room 101 history reads: J1 created, J4 created, J1 scheduled, J1 moved. Then try moving J3 to 2027-04-06, 10:00–11:00. It is rejected, and J3 keeps its old time.
3. Tomas starts and finishes J2. Imani starts J3. From Tomas's session, send a request straight to the server (skipping the page) to finish J3. It is rejected. Priya cannot move J2. Restart the server. Open work reads J3, J1, J4.
4. Create J5 in Lab 1, "Loose socket". In two sessions as Priya, at the same moment, schedule J4 for Tomas on 2027-04-07, 09:00–10:00, and J5 for Tomas that day, 09:30–10:30. Exactly one succeeds. The other stays Unscheduled.

## Hints

- Write the overlap test for two time ranges before building any calendar.
- A job shows its current plan. Its history needs what the plan used to be.

## Extra challenge

Add a follow-up visit linked to the original job.
