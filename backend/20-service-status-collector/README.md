# 20. Service Status Collector

Build a service that checks other services and reports each outage once. It helps a support volunteer notice real problems without repeated alerts.

**Time:** about 10–14 hours

Before you start, you should know how to make HTTP requests with a timeout (a longest wait), run requests side by side, and save state changes.

## What to build

- Make simulated `search` and `jobs` services in a separate program. `PUT /demo/{service}` takes `mode`: `ok` (reply `200`), `error` (reply `500`) or `slow` (reply after 5 seconds). It returns `200`; unknown names return `404`, and bad modes `400`.
- On the collector, `POST /rounds` takes `at`, a UTC time. It checks both services together, waiting at most 2 seconds, then returns `201` with `at` and both results.
- A result is `ok` for `200`, `unknown` for a timeout, and `down` for another status or a refused connection.
- Repeating a saved `at` returns `200` with the saved round, without checking again. An older unsaved time returns `409`; an invalid time returns `400`. Handle rounds one at a time.
- `GET /status` returns `200` with each service's latest `state` and `checkedAt`, both `null` before any check.
- An outage opens on the second `down` in a row, and the next `ok` closes it. Skip over `unknown` results when counting: `down`, `unknown`, `down` counts as two in a row.
- `GET /outages` returns `200` with `service`, `startedAt` (the first `down`) and `endedAt` (the closing `ok`, or `null`).
- `GET /alerts` returns `200`, with one `opened` and one `closed` record per outage. No real messages are sent.
- Keep rounds, outages and alerts after a restart.

## Sample rounds

Times are on `2027-08-01`, in UTC. Set each mode before sending the round.

| Round time | search | jobs |
| :--- | ---: | ---: |
| 10:00 | `ok` | `ok` |
| 10:01–10:03 | `ok` | `error` |
| 10:04 | `ok` | `slow` |
| 10:05 | `ok` | `ok` |
| 10:06 | `error` | `ok` |
| 10:07 | `slow` | `ok` |
| 10:08 | `error` | `ok` |
| 10:09 | `ok` | `ok` |

## Build and check

1. Collect. Send 10:00 and 10:01. Status shows `search` `ok` and `jobs` `down`. There are no outages or alerts.
2. Open once. Send 10:02 and 10:03. There is one `jobs` outage, started at 10:01, and one alert. Repeat 10:03 and get `200` with no new alert. Send 10:00:30 and get `409`.
3. Time out and recover. Send 10:04. It returns in about 2 seconds, `jobs` is `unknown`, and its outage stays open. Restart the collector and send 10:05. The outage ends at 10:05, and there are two alerts.
4. Skip the unknown. Send 10:06, 10:07 and 10:08. At 10:08, a `search` outage opens, started at 10:06. There are three alerts. Set both modes to `ok`, then send 10:09 ten times at once. One reply is `201` and nine are `200`. The outage ends at 10:09. In total there are two outages and four alerts.

## Hints

- One check result and one outage are different records.
- Think about which facts you need after a restart to know that a `down` is the second.

## Extra challenge

Show a timeline of how long each service spent in each state.
