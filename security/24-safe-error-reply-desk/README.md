# 24. Safe Error Reply Desk

Build a small order service whose errors tell callers enough to act, but nothing about its insides. It helps a support team trace a failure without showing attackers paths, code or secrets.

**Time:** about 8–12 hours

Before you start, you should know HTTP methods and status codes, request headers, JSON and error handling in your language.

## What to build

- `GET /orders/{id}` (digits only) and `POST /orders` with text `item` (1–40 characters) and whole `qty` (1–9). Extra fields are ignored.
- Send test tokens as `Authorization: Bearer <token>`. Order 1 belongs to mira, order 2 to dev.
- Check in this order and stop at the first failure: unknown path `404 not_found`; wrong method `405 method` with an `Allow` header; bad token `401 sign_in`; body over 1,024 bytes `413 too_large`; broken JSON `400 bad_json`; bad fields `400 bad_input` with `fields` listed as item, then qty; missing or another user's order `404 not_found`.
- Storage down gives `503 unavailable`; any other failure gives `500 internal`.
- Error bodies hold only `error`, a fixed `message` per error, `requestId` and, where stated, `fields`.
- Accept a caller's `X-Request-Id` if it is 8–32 letters, digits or hyphens; otherwise make a random one. Return it in that header.
- Write one private log line per error: ID, status, error, route pattern and, for `500`, the exception text and stack trace (the list of code lines). Never log headers or bodies. Replace known secrets with `[secret]`.
- If logging fails, send the same reply anyway. `explain ID` prints matching log lines.
- A test mode accepts `X-Fault: db_down`, `crash` or `log_down`.

## Sample requests

Secrets: tokens `zz-mira-token` and `zz-dev-token`, database password `zz-db-pass`. A `crash` throws this text: `C:\shop\db.py failed: db://admin:zz-db-pass@10.0.0.5/shop`.

| # | Request | Token | Extra |
| :--- | :--- | ---: | ---: |
| 1 | `GET /orders/1` | mira | |
| 2 | `GET /orders/2` | mira | |
| 3 | `GET /orders/99` | mira | |
| 4 | `GET /orders/abc` | mira | |
| 5 | `GET /orders/1` | none | |
| 6 | `GET /nothing` | none | |
| 7 | `DELETE /orders/1` | none | |
| 8 | `POST /orders` `{"item":"tea","qty":2}` | mira | |
| 9 | `POST /orders` `{"item":"tea","qty":2` | mira | |
| 10 | `POST /orders` `{"item":"","qty":10}` | mira | |
| 11 | `POST /orders`, body of 1,025 bytes | mira | |
| 12 | `POST /orders` `{"item":` | none | |
| 13 | `GET /orders/1` | mira | `db_down` |
| 14 | `GET /orders/1` | mira | `crash` |
| 15 | `GET /orders/99` | mira | `log_down` |
| 16 | `GET /orders/1` | mira | ID `abc 123 xyz` |
| 17 | `GET /orders/1` | mira | ID `req-7` |

Unless shown, send ID `req-00` plus the two-digit row number, such as `req-0001`.

## Build and check

1. Build the routes with no error handling beyond your framework's default. Send row 14 and record everything the reply reveals.
2. Add the error rules. Rows 1–7 give `200`, `404`, `404`, `404`, `401`, `404`, `405`. Replies 2 and 3 differ only in request ID.
3. Rows 8–12 give `201`, `400 bad_json`, `400 bad_input` (`item`, `qty`), `413`, `401`. Rows 13–15 give `503`, `500`, `404`.
4. Rows 16 and 17 return `200` with new IDs. Send all 17 to a fresh start: there are 12 log lines (none for 15). No reply contains `zz`, `C:\`, `10.0.0.5` or a stack trace. The log contains `10.0.0.5` and `[secret]` but never `zz`. `explain req-0014` finds the crash.

## Hints

- One central error handler is easier to audit than many.
- Check what your framework replies before your code runs.

## Extra challenge

Write a test that throws errors containing random secrets and proves none reach a reply.
