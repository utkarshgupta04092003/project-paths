# 19. Webhook Delivery Service

Build a service that sends events to other programs and retries failures. A **webhook** is an HTTP request sent when something happens. It helps a booking app keep partner tools informed.

**Time:** about 10–14 hours

Before you start, you should know how to send HTTP requests from code, run background work, and save state that survives a restart.

## What to build

- `POST /receivers` takes `id` and a local `url`, returning `201`. A used ID returns `409`; invalid input returns `400`.
- `POST /events` takes `eventId`, `type` and `data`, returning `202` (accepted for later work). It creates one delivery per registered receiver. An identical repeat returns `200` and adds nothing; changed content returns `409`. Invalid input returns `400`.
- Send each event as JSON with those three fields. A `2xx` status is success. Other statuses, a refused connection or no reply within 2 real seconds are failures.
- Allow 4 attempts in total. After failures 1, 2 and 3, wait 10, 20 and 40 seconds, then mark the delivery `failed` after failure 4.
- `GET /events/{eventId}/deliveries` returns `200`, ordered by receiver ID, or `404`. Show `receiverId`, `status` (`pending`, `delivered`, `failed`), `nextAttemptAt` (or `null`) and `attempts`, each with its time and result: a status code, `timeout` or `refused`.
- One slow or failing receiver must not delay another.
- `PUT /test/clock` takes `now`, holds it, and returns `200`. Due attempts then run. In test mode, send nothing until the clock is set, including after a restart.
- Keep receivers, events and attempts after a restart.

## Sample setup

Make two tiny receiver programs that log every request. `steady` always returns `200`. `flaky` returns `500` for the first `data.failTimes` requests for an event ID, then `200`. If `data.slow` is true, it waits 5 seconds before replying.

| Event ID | failTimes | slow |
| :--- | ---: | ---: |
| e1 | 2 | false |
| e2 | 10 | false |
| e3 | 0 | false |
| e4 | 0 | false |
| e5 | 0 | true |

Use `type` `booking.created`. Each event's `data` holds its `failTimes` and `slow`.

## Build and check

After each send or clock change, wait 3 seconds before reading results.

1. Deliver. Set the clock to `2027-07-01T10:00:00Z`, register both, and post e1. `steady` is delivered. `flaky` has one `500`, next at 10:00:10.
2. Retry. At 10:00:09, nothing happens. At 10:00:10, attempt 2 fails. At 10:00:30, attempt 3 succeeds. `steady` logged e1 only once.
3. Give up. At 10:01:00, post e2 and e3. e3 reaches both. Set 10:01:10, then 10:01:30, then 10:02:10, waiting after each. `flaky` ends `failed` for e2 after 4 attempts. At 10:10:00, no fifth attempt occurs.
4. Recover. At 10:20:00, stop `flaky` and post e4. Its attempt is `refused`. Restart the service and `flaky`, then set 10:20:10. e4 is delivered on attempt 2. Posting e4 again returns `200` and sends nothing. Post e5: `steady` receives it at once, while `flaky` records `timeout`.

## Hints

- Save the event and its deliveries before replying.
- A crash just after a receiver accepts may cause a second send. The event ID lets receivers spot it.

## Extra challenge

Add a manual retry for one failed delivery, without erasing its history.
