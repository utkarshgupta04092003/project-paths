# 32. Page Change Watcher

Build a tool that checks web pages and tells you only when their content really changes. It helps someone follow a club notice or a price list without reloading it.

**Time:** about 9–13 hours

Before you start, you should know HTTP requests, headers and status codes, JSON, and how to run a small local web server.

## What to build

- `pagewatch CONFIG STATE` checks each page once, printing `NAME: RESULT`.
- Send the saved `ETag` (the server's version label) as `If-None-Match`. Status 304 is a good reply that means unchanged.
- For a 200, clean the text: trim lines, turn runs of spaces into one, drop blank lines and lines starting with an `ignore` prefix. Save it and the new `ETag`; with no `ETag`, forget the old one.
- The first good reply is `saved`. Later results are `unchanged`, `changed` or `reordered` (same lines, new order). For `changed`, print `- LINE` for removed copies in old order, then `+ LINE` for added ones in new order.
- Any other status, no connection, a reply over 5 seconds or empty cleaned text is `error`, and changes no saved text or `ETag`.
- Alerts go to `alerts.log`, one line each: `changed`, `reordered`, `down` (on the third error in a row, once) and `recovered` (first good reply after `down`).
- Exit with 1 if this run added alerts, else 0. A bad config or damaged state exits with 2 before any request.

## Sample server

Write a server where the Nth request to `/club` gets row N (later ones repeat row 13), and log the `If-None-Match` received. Body A is:

```text
Club news
Updated: 09:00
Practice Monday
Practice Monday
Fee   200
```

Config: `{"pages":[{"name":"club","url":"http://127.0.0.1:8000/club","ignore":["Updated:"]}]}`.

| Row | Status | ETag | Body |
| :--- | ---: | ---: | ---: |
| 1 | 200 | `a1` | A |
| 2 | 304 | none | none |
| 3 | 200 | `a2` | A with `Updated: 10:00` |
| 4 | 200 | `a3` | A with `Fee 200` and blank lines added |
| 5 | 200 | `a4` | A with `Fee 250` |
| 6 | 500 | none | none |
| 7 | 200 | `e` | empty |
| 8 | 404 | none | none |
| 9 | 503 | none | none |
| 10 | 304 | none | none |
| 11 | 200 | `a5` | row 5 with one `Practice Monday` removed |
| 12 | 200 | none | `Practice Monday`, `Club news`, `Fee 250` |
| 13 | 200 | none | as row 12 |

## Build and check

1. Run four times: `saved`, then three `unchanged`, with no alerts. Request 5 sends `a3`.
2. Run 5 is `changed`, showing `- Fee 200` and `+ Fee 250`, and exits with 1.
3. Runs 6–9 are `error`; only run 8 alerts `down`. Run 10 is `unchanged` and alerts `recovered`. Requests 6–11 all send `a4`.
4. Run 11 shows only `- Practice Monday`. Run 12 is `reordered`, and 13 is `unchanged` after sending no `ETag`. The log has 5 alerts. Add a second page on a closed port: its third run alerts `down`, while `club` is still checked. Damage `STATE`: exit code 2, no requests.

## Hints

- Keep fetching, cleaning and comparing in separate functions.
- Replace the state file safely, through a temporary file.

## Extra challenge

Also support `Last-Modified` with `If-Modified-Since`.
