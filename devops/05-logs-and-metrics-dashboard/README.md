# 05. Logs and Metrics Dashboard

Record what a web app does and turn the records into a dashboard with alerts. It helps whoever runs the app notice errors and slowness.

**Time:** about 10–14 hours

Before you start, you should know how to add code that runs around every request, parse JSON, and group and sort lists.

## What to build

- The app writes one JSON line per request to a log file: `time`, `requestId`, `method`, `path`, `status`, `durationMs`. Use header `X-Request-Id` if given, otherwise make one. Do not log query strings.
- In test mode only, headers `X-Test-Time` and `X-Test-Duration` replace the recorded time and duration.
- A separate collector reads the log and updates a dashboard (web page or terminal screen) within 5 seconds.
- For each minute show requests, errors (status 500 or higher), error rate (one decimal, halves round up) and p95 duration. p95: sort durations and take position `0.95 × n`, rounded up, counting from 1.
- Show empty minutes between the first and last, with 0 requests and `-` for rate and p95.
- A minute is **ALERT** if p95 is over 500, or it has at least 5 requests and an error rate over 20%. Otherwise it is **OK**.
- Skip and count unreadable lines. Restarting the collector must not double any number.

## Sample traffic

`GET /ok` and `GET /slow` return 200, `GET /fail` returns 500, and `GET /nope` returns 404. `/slow?ms=N` first waits N milliseconds; leave `ms` out here. Use date 2026-03-01 (UTC). In each minute, send requests at seconds 0, 1, 2 and so on.

| Minute | Requests and durations in ms |
| :--- | :--- |
| 10:00 | 9 × `/ok`: 10, 20, ... 90; 1 × `/slow`: 900 |
| 10:01 | 18 × `/ok`: 100; 1 × `/fail`: 30; 1 × `/slow`: 900 |
| 10:03 | 3 × `/ok`, 2 × `/fail`, 1 × `/nope`: all 50 |
| 10:04 | 1 × `/ok`, 3 × `/fail`: all 10 |

## Build and check

1. Send the table, then `/ok?token=abc123` at 10:05:00 with duration 10 and request ID `demo-1`. The log has 41 valid lines, contains `demo-1`, and never contains `abc123`.
2. Start the collector. Expect:

| Minute | Requests | Errors | Rate | p95 | State |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 10:00 | 10 | 0 | 0.0% | 900 | ALERT |
| 10:01 | 20 | 1 | 5.0% | 100 | OK |
| 10:02 | 0 | 0 | - | - | OK |
| 10:03 | 6 | 2 | 33.3% | 50 | ALERT |
| 10:04 | 4 | 3 | 75.0% | 10 | OK |
| 10:05 | 1 | 0 | 0.0% | 10 | OK |

3. Append `not json` to the log. One line is reported skipped and the table is unchanged. Restart the collector: same table.
4. Send `/fail` at 10:04:30 with duration 10. Without restarting, 10:04 becomes 5 requests, 4 errors, 80.0%, p95 10, ALERT.

## Hints

- A line may be only half written when you read it.
- Decide what you remember between reads, and what you rebuild.

## Extra challenge

Add a filter that shows all log lines for one request ID.
