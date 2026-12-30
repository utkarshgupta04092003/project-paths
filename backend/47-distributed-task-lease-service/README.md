# 47. Distributed Task Lease Service

Build a service that lends each job to one worker for a short time and takes it back if the worker disappears. It helps a team run background jobs on several machines without losing any.

**Time:** about 12–16 hours

Before you start, you should know how to run several processes, update a database record only if it has not changed, and control time in tests.

## What to build

- `POST /jobs` takes a non-empty `name` and returns `201` with `jobId`.
- `POST /claims` takes a non-empty `workerId`. It picks the oldest claimable job and returns `200` with `jobId`, `token`, and `leaseUntil`, 30 seconds ahead. Each claim gets a new token and adds 1 to `attempts`. If none is claimable, return `204`.
- A lease (temporary ownership) expires when time reaches `leaseUntil`. The job is then claimable again, unless it has had 3 attempts; then it is `dead`.
- `POST /jobs/{jobId}/finish` takes `token` and a non-empty `result`. A token that is not the job's latest returns `409` `stale_token`. For the latest token: a done job returns `200` for the same result and `409` `already_done` for a different one; an expired lease returns `409` `lease_expired`; otherwise save the result, mark it `done`, and return `200`.
- `GET /jobs/{jobId}` returns `200` with `status` (`waiting`, `leased`, `done`, or `dead`), `workerId` (only while leased or done), `result`, and `attempts`.
- Unknown job IDs return `404`. Missing or empty fields return `400`. Keep everything after a restart.
- Let tests set the server time. Also write a worker that claims, waits a set number of seconds, finishes, and repeats. After a `204`, it waits one second and asks again.

## Sample jobs

| Job | Created in | Workers |
| :--- | ---: | ---: |
| `report` | Step 1 | `w1`, `w2` |
| `email`, then `resize` | Step 3 | `w1`, `w2`, `w3` |
| `n01`–`n50` | Step 4 | `w1`–`w5` |

## Build and check

1. Race for one job. At 09:00:00, create `report`. `w1` and `w2` claim together. One gets `200`, lease until 09:00:30; call it A. The other, B, gets `204`.
2. Recover it. At 09:00:29, B gets `204`. At 09:00:30, A's finish gets `409` `lease_expired`. B claims and gets a new token; attempts is 2. A's finish now gets `409` `stale_token`. B finishes with `ok` (`200`), repeats it (`200`), then sends `other` (`409` `already_done`).
3. Give up eventually. At 09:02:00, create `email` then `resize`. `w1` gets `email`, `w2` gets `resize`, and `w3` gets `204`. `w2` finishes `resize`. At 09:02:30 and 09:03:00, `w2` claims `email` again. At 09:03:30, a claim gets `204`, and `email` is `dead` with 3 attempts.
4. Use real time. Create `n01`–`n50` and start five workers, each working 5 seconds. Kill one while it holds a job. All 50 become `done`. The interrupted job has 2 attempts and the rest have 1. Restart the service and check that the results remain.

## Hints

- Choosing a job and marking it leased must be one step.
- A worker that was only slow will still try to finish. Plan for it.

## Extra challenge

Let a worker extend its own live lease (a heartbeat), so jobs longer than 30 seconds can finish.
