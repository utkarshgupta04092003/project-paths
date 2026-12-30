# 12. API Usage Meter

Build an API that counts each account's requests and stops them at a daily limit. It helps a small service owner share capacity fairly.

**Time:** about 7–10 hours

Before you start, you should know how to read and set HTTP headers (extra named values on a request or reply), save records that survive a restart, and send requests at the same time.

## What to build

- Each request to `/echo` or `/usage` carries an `X-Api-Key` header that names an account. A missing or unknown key returns `401` and counts nothing.
- `GET /echo?text=hello` returns `200` with `text` and `remaining`, the requests left today. Each account may make 3 counted requests per UTC day.
- If the limit is used up, return `429` (too many requests), with a `Retry-After` header: the seconds until the next UTC midnight, rounded up. Check the limit before checking `text`. A `429` reply is not counted.
- If there is allowance left but `text` is missing or blank, return `400`. This request **does** count.
- `GET /usage` returns `200` with `used`, `limit`, `remaining` and `resetsAt`. It is never counted.
- A new day starts at exactly `00:00:00Z`. Unused requests do not carry over.
- Keep counts after a restart. Requests that arrive together must never pass the limit.
- `PUT /test/clock` takes `now`, holds the server time there, and returns `200`.

## Sample accounts

| Account | Key | Daily limit |
| :--- | ---: | ---: |
| maple | `demo-maple` | 3 |
| otter | `demo-otter` | 3 |

These keys are made up for testing. Set both accounts up when the server starts, without resetting saved counts.

## Build and check

1. Count requests. Set the clock to `2027-05-10T23:00:00Z`. Send `text=hi` three times as maple. Each returns `200`, with `remaining` 2, 1 and 0.
2. Enforce the limit. Send a fourth maple request. It returns `429` with `Retry-After: 3600`. Maple's usage shows `used` 3 and `resetsAt` `2027-05-11T00:00:00Z`. Otter's shows `used` 0 and `remaining` 3. A request with no key returns `401`.
3. Count together. As otter, call `/echo` with no `text` and get `400`; `used` is now 1. Send 10 valid otter requests at once. Exactly 2 return `200` and 8 return `429`. Restart the server, set the clock to `2027-05-10T23:59:59.500Z`, and send one maple request. It returns `429` with `Retry-After: 1`.
4. Reset. Set the clock to `2027-05-11T00:00:00Z`. Otter's usage shows `used` 0. A maple request returns `200` with `remaining` 2.

## Hints

- What happens if two requests both read "2 used" before either saves?
- A count can be stored under both the account and the date. Then no midnight cleanup job is needed.

## Extra challenge

Add an hourly limit beside the daily one. Decide which wait time to report when both are used up.
