# 49. Traffic Replay Test Harness

Build a tool that sends the same saved requests to two versions of an API and reports differences. It helps a developer check a new version before release.

**Time:** about 12–18 hours

Before you start, you should know how to call an HTTP API from code, compare nested JSON values, and run two servers on different ports.

## What to build

- Make a small task API. `POST /tasks` takes `title` and returns `201` with `id`, `title`, `done`, and `createdAt`; a blank title gives `400` `{"error":"blank_title"}`. `GET /tasks` returns `200` `{"tasks":[...]}` in creation order. `PATCH /tasks/{id}` takes `done` and returns `200` with the task, or `404` `{"error":"not_found"}`. `POST /reset` returns `204`, empties the data, and restarts IDs at 1.
- Run it as version A and version B. B's clock is one hour ahead.
- `POST /replays` on the harness takes `targetA`, `targetB`, `requests`, and `ignore`. It resets each target, sends requests in order, and returns `201` with `id`, `total`, `same`, `different`, and `differences`. `GET /replays/{id}` returns `200` with that report, or `404`. Keep reports after a restart.
- Each difference has `request`, `field`, `a`, and `b`. Compare status codes (field `status`) and JSON bodies. Key order does not matter; array order does. An absent field shows as `"missing"`.
- An ignored field, such as `tasks[].createdAt`, may differ in value but must still be present or absent in both.
- A request may save a response field and use it later. Each target keeps its own saved values.
- Return `400` for an empty request list or a placeholder no earlier request saves. Return `502` if a target cannot be reached, and save no report.

## Sample requests

| Name | Method and path | Body |
| :--- | ---: | ---: |
| `milk` (save `id` as `taskId`) | `POST /tasks` | `{"title":"Buy milk"}` |
| `bread` | `POST /tasks` | `{"title":"Buy bread"}` |
| `blank` | `POST /tasks` | `{"title":" "}` |
| `list` | `GET /tasks` | none |
| `finish` | `PATCH /tasks/{taskId}` | `{"done":true}` |
| `absent` | `PATCH /tasks/999` | `{"done":true}` |
| `again` | `GET /tasks` | none |

## Build and check

1. Compare everything. With `ignore` empty, expect total 7, same 2, different 5. There are 7 differences, all `createdAt`: one each for `milk`, `bread`, and `finish`, two each for `list` and `again`.
2. Ignore clock noise. Ignore `createdAt` and `tasks[].createdAt`: same 7, different 0. Run again and get the same counts.
3. Plant bugs, one at a time, keeping that ignore list. First, B replies to `PATCH` correctly but does not save it: only `again` differs, at `tasks[0].done`, A true and B false. Second, B returns `200` for creation: `milk` and `bread` differ at `status`.
4. Guard the report. Make B omit `createdAt`: different 5, with 7 `"missing"` values for `b`. Send `{other}` as a placeholder and get `400`. Stop B and get `502`. Restart the harness and read an earlier report.

## Hints

- Walk both JSON values together and build the field path as you go.
- A shared saved ID can hide a bug when the two versions number tasks differently.

## Extra challenge

Add response times, and flag requests where B is slower than a limit you choose.
