# 25. Live Config Reload

Build a service that takes new settings while it keeps running. It helps an operator change behaviour without dropping requests, and without one typo breaking the service.

**Time:** about 11–15 hours

Before you start, you should know how to write a web server that handles several requests at once, read JSON, and share data safely between them.

## What to build

- Settings are in one JSON file with exactly these keys: `port` (whole number), `limit` (1–10), `page_size` (1–50), `max_page` (1–50) and `greeting` (text of 1–20 characters). If `page_size` exceeds `max_page`, `page_size` is the bad key.
- `POST /admin/reload` reads the file. It returns 200 with `applied` or `unchanged`, or 400 naming every bad key. A rejected reload changes nothing. `port` cannot change while running.
- The live settings have a version, starting at 1. Only `applied` raises it. Values decide whether something changed, not file text.
- `GET /items` returns the greeting, version and the first `page_size` of 50 items. `?size=N` asks for N items, cut to `max_page`. N below 1 gives 400.
- `GET /slow` takes 10 seconds. At most `limit` may run at once; others get 429. A request uses the settings and version from when it started.
- At startup, a bad file stops the service with an error.

## Sample files

The first file, `f0`:

```json
{"port":8080,"limit":3,"page_size":5,"max_page":20,"greeting":"hello"}
```

Every file below is `f0` with only these changes. To load a file means to save it as the settings file and call reload.

| File | Change |
| :--- | ---: |
| f1 | limit 5 |
| f2 | limit 5, keys in another order |
| f3 | limit 11 |
| f4 | limit 5, page_size 25 |
| f5 | limit 5, page_size 20 |
| f6 | limit 0, greeting of 21 letters |
| f7 | limit 5, page_size 30, max_page 40 |
| f8 | limit 2, port 9000 |
| f9 | cut off halfway |
| f10 | limit `"5"` (text) |
| f11 | extra key `limt` with 4 |
| f12 | no file at all |
| f13 | limit 1, greeting `bye` |

## Build and check

1. Start with `f0`, then load `f1` to `f6` in order. Results: applied (version 2), unchanged, rejected `limit`, rejected `page_size`, applied (3), rejected `limit` and `greeting`.
2. Load `f7` to `f12`. `f7` is applied (4); all others are rejected. `/items` then gives 30 items, `?size=45` gives 40, `?size=1` gives 1 and `?size=0` gives 400. The process ID has not changed.
3. Load `f0`: applied (5). Start three `/slow` calls, then load `f13`: applied (6). A fourth `/slow` gets 429. The first three return 200 with `hello` and version 5. Afterwards, send two together: one returns `bye` and version 6, the other 429.
4. Make file A (`f0` with greeting `A`, page_size 3) and file B (greeting `B`, page_size 7). Load A. While clients keep calling `/items`, switch and reload 200 times. Every reply is `A` with 3 items or `B` with 7, and none fails. Then save `f3` and restart: the service refuses to start.

## Hints

- Build and check the whole new settings object before anyone can see it.
- What could happen if a request reads the greeting, then reads the page size a moment later?

## Extra challenge

Watch the file and reload by itself, even when an editor saves in several small writes.
