# 18. Scoped Service Credentials

Build a report service that other programs use with limited, short-lived keys. It helps an owner replace a key without breaking the program that uses it.

**Time:** about 11–15 hours

Before you start, you should know HTTP APIs, request headers, persistent storage and time-based tests.

Run it on your computer with made-up reports. Use a vetted library for secure random values and hashing; never invent your own.

## What to build

- A test admin key, sent in a header, protects `POST /credentials` (`team`, `scopes`, `minutes` 1–120), `POST /credentials/{id}/rotate` (`minutes`), `POST /credentials/{id}/revoke` and `GET /credentials`.
- Teams are `red` and `blue`. Scopes (allowed actions) are `read` and `write`.
- Issuing returns `201` with an ID and a random secret, shown once. Store only the secret's hash (one-way fingerprint).
- `GET /reports/{team}` needs `read` and returns `200`. `POST /reports/{team}` needs `write` and returns `201`.
- A missing, wrong, expired or revoked credential gets `401`. A valid one without the scope, or for another team, gets `403`.
- A credential works while current time is before its expiry.
- Rotate means issue a replacement with the same team and scopes (`201`). The old one then ends after five minutes or at its original expiry, whichever is earlier.
- Rotating a revoked, expired or already rotated credential gets `409`.
- Revoke returns `204` and stops only that credential, at once.
- Credentials survive restart. A test clock sets the minute.

## Sample credentials, issued at minute 0

| Name | Team | Scopes | Expires at |
| :--- | ---: | ---: | ---: |
| R | red | read | 60 |
| W | red | read, write | 120 |
| B | blue | read | 90 |
| X | blue | read, write | 30 |
| S | red | write | 120 |
| T | blue | read | 120 |

## Build and check

1. At minute 0: R reads red (`200`) but cannot write (`403`); W reads and writes red; B cannot read red (`403`); S can write but not read red. No key, or R with one secret character changed, gets `401`. Neither storage nor the list contains any secret.
2. At 20, rotate R for 60 minutes, creating R2 (expires 80). At 24, R and R2 read red. At 25, R gets `401`, R2 `200`.
3. At 28, rotate X for 60, creating X2. At 29, both read blue, and rotating X again gets `409`. At 30, X gets `401` although five minutes have not passed; X2 works.
4. At 40, revoke B and rotate W for 30, creating W2. At 41, revoke W2: W2 gets `401`, W still reads. At 44, W works; at 45, `401`. Restart. At 79, R2 reads red. At 80, R2 and B get `401`, X2 and T read blue, and S writes red.

## Hints

- Put the credential ID inside the key so you can find its record without trying every hash.
- Check the key first, then what it may do.

## Extra challenge

Record the last use of each credential and list the ones unused for 30 minutes.
