# 26. Share Data with One Site

Build an API that lets one other website read a signed-in user's data, and no others. It helps a team connect a dashboard without opening private data to every page.

**Time:** about 9–13 hours

Before you start, you should know HTTP headers, cookies, `fetch` in the browser and that an origin is scheme, host and port together.

## What to build

- Run the API at `http://127.0.0.1:8400`, a trusted page at port 8401 and an untrusted page at 8402. `/test-login` sets a session cookie (`HttpOnly; SameSite=Lax`).
- CORS (cross-origin resource sharing) is the set of headers that lets a page read another origin's reply. Only the exact origin `http://127.0.0.1:8401` is trusted.
- `GET /summary` returns `{"count":N}`, the user's note count, or `401`.
- `POST /notes` takes JSON `{"text":"..."}` (1–100 characters, else `400`) and returns `201`. Check in order: a present but untrusted `Origin` gets `403`; no session `401`; content type not `application/json` `415`.
- Every reply from those two paths has `Vary: Origin` (tells caches the reply depends on the caller). For the trusted origin, errors included, add `Access-Control-Allow-Origin` with that origin and `Access-Control-Allow-Credentials: true`.
- A preflight is the browser's `OPTIONS` question before some requests. For `/notes`, return `204` only for the trusted origin asking for `POST` and no header but `content-type`. Include the two headers above, `Access-Control-Allow-Methods: POST` and `Access-Control-Allow-Headers: content-type`. Otherwise `403` without CORS headers. Preflights need no cookie.
- `GET /public/hours` is public: `Access-Control-Allow-Origin: *`.

## Sample requests

Mira starts with two notes. "Yes" means her session cookie is sent.

| # | Request | Origin | Cookie |
| :--- | :--- | ---: | ---: |
| 1 | `GET /summary` | 8401 | yes |
| 2 | `GET /summary` | 8402 | yes |
| 3 | `GET /summary` | `http://localhost:8401` | yes |
| 4 | `GET /summary` | `http://127.0.0.1:8401.evil.test` | yes |
| 5 | `GET /summary` | `https://127.0.0.1:8401` | yes |
| 6 | `GET /summary` | `null` | yes |
| 7 | `GET /summary` | (none) | yes |
| 8 | `GET /summary` | 8401 | no |
| 9 | `GET /public/hours` | 8402 | no |
| 10 | preflight: `POST`, `content-type` | 8401 | no |
| 11 | preflight: `POST`, `content-type` | 8402 | no |
| 12 | preflight: `DELETE` | 8401 | no |
| 13 | preflight: `POST`, `content-type,x-debug` | 8401 | no |
| 14 | `POST /notes`, JSON | 8401 | yes |
| 15 | `POST /notes`, `text/plain` | 8402 | yes |
| 16 | `POST /notes`, JSON | 8401 | no |
| 17 | `POST /notes`, `text/plain` | 8401 | yes |

A short port number means `http://127.0.0.1:` plus that port.

## Build and check

1. Build a weak `/summary` that copies any `Origin` into the allow header, with credentials. Sign in, then `fetch` with `credentials: "include"` from both pages: both read `count: 2`.
2. Apply the rules. Page 8401 reads 2; page 8402 gets a network error. In a hand-sent tool, rows 1–8 give `200` except row 8 (`401`). Only 1 and 8 have an allow header. All eight vary on `Origin`.
3. Temporarily answer `*` with credentials: even 8401 cannot read it. Restore. Row 9 returns `*`. Rows 10–13 give `204`, `403`, `403`, `403`.
4. Rows 14–17 give `201`, `403`, `401`, `415`. The count is now 3. Post from the 8401 page: the network panel shows a preflight, then `201`, and the count is 4.

## Hints

- Compare whole strings. Prefix or substring checks let lookalikes in.
- CORS controls what browser pages read. It is not a sign-in check.

## Extra challenge

Let a second trusted origin read but not write.
