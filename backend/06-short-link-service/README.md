# 06. Short Link Service

Build an API that turns long URLs into short links. It helps a teacher share links and see how often they are opened.

**Time:** about 6–10 hours

Before you start, you should know how an HTTP redirect works (a response that sends the client to another URL), how to read response headers, and how to save records so they survive a restart.

## What to build

- `POST /links` takes a `url` and an optional `expiresInSeconds`. Return `201` with `code`, `url`, `expiresAt`, and `visits` of 0. The server creates a unique `code` of 6 letters or digits. Without an expiry, `expiresAt` is `null`. Posting the same URL again creates a new link.
- Return `400` if `url` does not start with `http://` or `https://` followed by a host, or if `expiresInSeconds` is given and is not a whole number above zero.
- `GET /{code}` returns `302` with the saved URL in the `Location` header and counts one visit. Return `404` for an unknown code. A link is expired when the time reaches `expiresAt`. An expired link returns `410` (gone) and does not count a visit.
- `GET /links/{code}` returns `200` with the same four fields, even for an expired link. It does not count a visit. Return `404` for an unknown code.
- Keep links and counts after a restart. Count every visit, even when many arrive together.
- Let your tests set the server's current time and hold it still, so you do not have to wait for links to expire.

## Sample links

| Name | URL | expiresInSeconds |
| :--- | ---: | ---: |
| Homework | `http://localhost:8000/docs/homework` | not sent |
| Class poll | `http://localhost:8000/poll?class=7` | 3600 |

The URLs do not need to work. You only check where the redirect points.

## Build and check

1. Create links. Set the time to 10:00:00 and create both. Each returns `201`, a different code, and 0 visits. Homework has an `expiresAt` of `null`. The poll expires at 11:00:00. Send `ftp://example.com/file` as a URL, then an `expiresInSeconds` of 0. Each returns `400`.
2. Redirect and count. Open the Homework code. Check for `302` and the exact Homework URL in `Location`. Open it again, then restart the server. `GET /links/{code}` shows 2 visits. Opening `/zzzzzz` returns `404`.
3. Check expiry. At 10:59:59, open the poll and get `302`. At 11:00:00, open it again and get `410`. The poll still shows 1 visit. Homework still returns `302` and now shows 3 visits.
4. Count together. Send 20 requests for the Homework code at the same time. All return `302`, and the count is 23.

## Hints

- Many HTTP clients follow redirects on their own. Turn that off so you can see the `302`.
- Think about what happens when two requests read the same count before either one saves it.
- Ask for the current time in one place in your code.

## Extra challenge

Let users choose a custom code. Decide which names are allowed, and what happens when a name is taken or clashes with `links`.
