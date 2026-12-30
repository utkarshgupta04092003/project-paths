# 55. Distributed Job Orchestrator

Build a server that hands out connected jobs to several workers. It helps a data team finish a nightly report even when a worker quits mid-job.

**Time:** about 16–24 hours

Before you start, you should know how to run background workers, model steps that depend on other steps, and update a record safely when many requests arrive.

## What to build

- `POST /runs` takes `jobs`, each with `id` and `needs` (jobs that must succeed first). Return `201` with a run `id`. Return `400` for no jobs, repeated IDs, unknown needs, or a loop.
- `POST /claims` takes `workerId`. Return `200` with `runId`, `jobId`, `token`, and `leaseUntil` for one ready job, oldest run first, then listed order. Return `204` if none is ready. A lease is a 30-second hold.
- `POST /claims/{token}/heartbeat` moves `leaseUntil` to 30 seconds from now and returns `200`. `POST /claims/{token}/complete` takes `status` (`succeeded` or `failed`) and a `reason` for failures. It returns `200`, also when repeated unchanged.
- For both, return `404` for an unknown token, and `409` for an expired or replaced one, or a changed completion.
- A lease expires when time reaches `leaseUntil`. A failed or expired job becomes ready again, up to 3 claims in total. Then it is `failed`, and jobs that depend on it are `blocked`.
- `GET /runs/{id}` returns `200` with run `status` (`running`, `succeeded`, or `failed`) and each job's `status`, `attempts`, and `reason`. A run fails when nothing more can happen and a job failed.
- Keep everything after a restart. Let tests set the server time.

## Sample workflow

| Job | Needs |
| :--- | ---: |
| load | nothing |
| clean | load |
| count | load |
| publish | clean, count |

## Build and check

1. Run in order. Set time to 10:00:00 and create a run. `w1` claims `load`; `w2` gets `204`. Complete it. `w1` then claims `clean` and `w2` claims `count`, both running together. Finish them, then `publish`. The run is `succeeded`. A two-job loop gets `400`.
2. Lose a worker. In a new run, finish `load`. `w1` claims `clean`; `w2` claims and finishes `count`. At 10:00:29, `w2` gets `204`. At 10:00:30, it claims `clean`, attempt 2. `w1` completing with its old token gets `409`. `w2` finishes `clean` and `publish`.
3. Fail for good. In a new run, finish `load` and `count`. Claim and fail `clean` three times with reason `bad input`. `publish` is `blocked`, its reason names `clean`, and the run is `failed`. A claim gets `204`.
4. Restart and compete. Create a run and claim `load`. Restart, keep time at 10:00:30, and complete it: `200`. Send 20 claims at once: two get `200`, 18 get `204`. At 10:00:50, heartbeat `clean`. At 10:01:00, one claim gets `count`, attempt 2. The next gets `204`.

## Hints

- Choosing a job and marking it claimed should be one step.
- A slow worker and a dead worker look the same to the server.

## Extra challenge

Let someone retry a failed job after fixing it. Unblock later jobs without rerunning successful ones.
