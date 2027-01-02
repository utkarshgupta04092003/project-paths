# 30. Upload Jobs Under Conditions

Build a file upload queue that waits for the right power and network conditions. It helps a field worker send files without draining the battery or mobile data.

**Time:** about 14–20 hours

Before you start, you should know asynchronous code (results that arrive later), saving records, and how phones limit background work.

## What to build

- Each job has an ID, a small file, and may require Wi-Fi, charging, or both. States: Pending, Sending, Done, Failed, Cancelled.
- A **wake** is the system giving your app time to work. Nothing sends offline, or at 15% battery or less while not charging. Take eligible, due jobs in ID order: at most 3 attempts per wake, one attempt per job.
- After temporary failures 1, 2 and 3, a job is due again 1, 2 and 4 minutes later. Failure 4 makes it Failed. A rejection fails it at once.
- The fake server keeps one copy per job ID, even if sent twice.
- A wake during a run is ignored. If the system stops a run, or the app closes, Sending returns to Pending without counting an attempt; discard the unfinished request. Cancelled jobs are never sent.
- Test controls set network (Offline, Mobile, Wi-Fi; only Wi-Fi counts as Wi-Fi), charging, battery, clock, **Wake**, **Wake twice at once**, **Stop** and **Hold** (server waits before storing).
- Register the same run code with your platform's background scheduler (Android WorkManager, iOS BGTaskScheduler).

## Sample jobs

| Job | Needs Wi-Fi | Needs charging | Fake server |
| :--- | ---: | ---: | ---: |
| J1 | no | no | accepts |
| J2 | yes | no | accepts |
| J3 | no | yes | accepts |
| J4 | yes | yes | accepts |
| J5 | no | no | fails once |
| J6 | no | no | rejects |
| J7 | no | no | stores, loses first reply |
| J8 | no | no | always fails |

A lost reply counts as a temporary failure.

## Build and check

1. Add J1–J8. Wake at 10:00 Offline, 80%, not charging; then at 10:01 on Mobile at 15%. Nothing is sent.
2. Mobile, 16%. Wake at 10:02: J1 Done, J5 fails, J6 Failed. At 10:02:30: only J7 and J8 are tried. At 10:03: only J5, now Done.
3. Wi-Fi, charging, 5%. Wake at 10:04: J2, J3, J4 Done. At 10:05: J7 Done, J8 fails. Wake at 10:07 and 10:11: J8 becomes Failed. The server holds exactly six files: J1–J5 and J7.
4. Add J9 (needs nothing) and turn Hold on. Wake, then Stop: J9 is Pending with 0 attempts. Wake again, force-close and reopen: still Pending, 0. Turn Hold off, add J10, cancel it, and Wake twice at once: J9 is sent once and stored once; J10 never.

Real schedulers decide when to run and promise no exact time, so these checks use the fake. Watching one real wake is optional. Use a phone or an Android emulator, because the iOS Simulator does not run background tasks. Follow the platform's testing guide.

## Hints

- Keep "may this job run now?" as a pure function of the job, clock and conditions.
- Save a state change before starting the request that depends on it.

## Extra challenge

Upload a large file in numbered parts and continue from the last confirmed part.
