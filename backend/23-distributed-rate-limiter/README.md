# 23. Distributed Rate Limiter

Build a request limit that several server instances (copies of one server) enforce together. It helps an API owner stop one account from using more than its share.

**Time:** about 7–11 hours

Before you start, you should know how to run two copies of a server on different ports, use a shared data store, and send requests at the same time from a script.

## What to build

- Run instances A and B. Both use one shared store that runs as its own process, so you can stop it.
- `POST /requests` takes the account name in an `X-Account` header. Return `400` if it is missing or blank.
- Each account may make 5 accepted requests in each clock minute, such as 10:00:00 up to, but not including, 10:01:00.
- An accepted request returns `200` with `remaining` and `resetAt` (the start of the next minute).
- Over the limit, return `429` (too many requests) with `remaining` 0, `resetAt`, and a `Retry-After` header: the seconds left until `resetAt`.
- The limit holds when requests arrive at both instances together. Restarting an instance or the store does not reset a count.
- If an instance cannot get an answer from the store within 1 second, return `503` (unavailable) with `error` set to `limiter_unavailable`. Never accept the request, and never count locally instead.
- In test mode, let each request set the current time in an `X-Test-Time` header.

## Sample accounts

| Account | Used for |
| :--- | ---: |
| ada | Steps 1 to 4 |
| ben | Step 1 |

All times below are on the same day.

## Build and check

1. Share one limit. At 10:00:10, send five requests for ada to A, B, A, B, A. All return `200`, with `remaining` 4, 3, 2, 1, 0 and `resetAt` 10:01:00. At 10:00:30, another for ada to B returns `429` with `Retry-After` 30. A request for ben returns `200` with 4 remaining. A request with no account returns `400`.
2. Cross the boundary. At 10:00:59, ada gets `429` with `Retry-After` 1. At 10:01:00, she gets `200` with 4 remaining.
3. Race. At 10:02:00, send four requests for ada. Then send one to A and one to B together. Exactly one returns `200` with 0 remaining. The other returns `429`. At 10:03:00, send 20 together, 10 to each instance. Exactly 5 return `200`, with each `remaining` value from 0 to 4 once. The other 15 return `429`.
4. Break things. Use 10:04:00 for this whole step. Send two requests and see 4, then 3 remaining. Restart A. A request to A shows 2. Stop the store. Send one request to each instance; both return `503`. Start the store. The next request returns `200` with 1 remaining.

## Hints

- Reading a count and then writing it back leaves a gap. Look for a single store operation that does both.
- Include the minute in what you count, so old windows do not need a reset job.

## Extra challenge

Add a second limit of 20 requests per hour. Report which limit stopped a request, and do not use up one limit when the other rejects.
