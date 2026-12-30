# 29. Priority Work Queue

Build a job queue where urgent work goes first but routine work is never forgotten. It helps a repair desk handle emergencies and still finish everyday requests.

**Time:** about 6–10 hours

Before you start, you should know how to build a JSON API, save state so it survives a restart, and stop two requests from taking the same record.

## What to build

- `POST /jobs` takes a `name` and a `priority` of `urgent` or `routine`. Return `201` with `id`, `name`, and `priority`. Return `400` for a blank name or any other priority.
- `POST /jobs/next` acts as the worker: it picks one waiting job, marks it done, and returns `200` with it. Return `204` (no content) when nothing is waiting. No real work is needed.
- Within one priority, the job added first runs first.
- Keep an urgent count. An urgent pick adds 1 if a routine job is waiting at that moment, and sets it to 0 if none is. A routine pick sets it to 0.
- To choose: if a routine job waits and the count is 3, take the oldest routine job. Otherwise take the oldest urgent job. With no urgent job, take the oldest routine job.
- Simultaneous picks never return the same job.
- Keep waiting jobs, their order, finished jobs, and the urgent count after a restart.

## Sample jobs

Add jobs in number order. `R` jobs are routine and `U` jobs are urgent. The name is the label.

| Group | Added in |
| :--- | ---: |
| R1–R10, then U1–U2 | Step 1 |
| U3–U9 | Step 2 |
| U10–U14, then R11 | Step 4 |
| U15–U16 | Step 4, at the end |

## Build and check

1. Jump the line. Add R1–R10, then U1 and U2. Three picks return U1, U2, R1. A priority of `high` returns `400`.
2. Stay fair. Add U3–U9. Six picks return U3, U4, U5, R2, U6, U7.
3. Restart. Restart the service. Four picks return U8, R3, U9, R4. A lost urgent count would give a different order.
4. Finish. Six picks return R5 to R10. The next returns `204`. Add U10–U14 and pick four times: U10, U11, U12, U13. Add R11. The next two picks return U14, then R11. Add U15 and U16 and send two picks together. One gets U15 and the other U16. One more returns `204`.

## Hints

- Test the choosing rule on a plain list before adding HTTP and storage.
- Do not rely on clock times to order jobs. Two jobs can share a time.
- Choosing a job, marking it done, and updating the count belong together.

## Extra challenge

Give some jobs a due time. Decide how an overdue routine job compares with urgent work, write the rule down, and let tests control the clock.
