# 13. Search Autocomplete Service

Build an API that suggests popular terms as a person types. It helps shoppers at a made-up garden store find things with fewer keystrokes.

**Time:** about 8–11 hours

Before you start, you should know how to build a JSON API, encode text in a URL, and sort by more than one value.

## What to build

- `PUT /terms/{term}` takes `uses`, a whole number of 0 or more. It returns `201` for a new term and `200` for an existing one. A term is 1–40 letters, digits or spaces, not only spaces. Case does not matter; keep the first spelling. Invalid input returns `400`.
- `DELETE /terms/{term}` returns `204`, or `404` if the term does not exist.
- Searches read an **index**, a separate copy arranged for fast lookup. Saving or deleting a term does not change it. `POST /index/rebuild` updates it and returns `200`. The server also builds it at startup.
- `GET /suggest?q=har&limit=5` returns `200` with `suggestions` (each has `term` and `uses`) and `stale`. `stale` is `true` when saved terms differ from the index.
- Match terms that start with `q`, ignoring case. Sort by `uses`, highest first, then alphabetically. An empty or missing `q` matches every term. No match gives an empty list.
- `limit` defaults to 5. Return `400` unless it is a whole number from 1 to 10.
- Keep terms after a restart. A search during a rebuild sees the whole old index or the whole new one.

## Sample terms

| Term | Uses |
| :--- | ---: |
| Harbor | 30 |
| Harvest | 10 |
| Garden | 20 |
| Hardware | 10 |

## Build and check

1. Build the index. Start empty and save all four terms. Each returns `201`. Search `har`: the list is empty and `stale` is `true`. Rebuild, then search `har` and `HAR`. Both give Harbor, Hardware, Harvest, with `stale` `false`.
2. Change a rank. Set Harvest to 40 and get `200`. Harbor is still first and `stale` is `true`. After a rebuild, the order is Harvest, Harbor, Hardware.
3. Check edges. An empty `q` gives Harvest, Harbor, Garden, Hardware. `q=zzz` gives an empty list. `limit=0` and `uses` of -1 each return `400`. Delete Harbor and get `204`. It still appears until you rebuild; then `har` gives Harvest, Hardware. Delete Harbor again and get `404`.
4. Restart and grow. After a restart, `har` still gives Harvest, Hardware. With a script, save `term00000` to `term09999`, where `uses` is the number in the name. Rebuild. `q=term0&limit=3` gives `term09999`, `term09998`, `term09997`. Set `term00000` to 20000. Send 100 searches while rebuilding: each first result is `term09999` or `term00000`. After the rebuild, it is `term00000`.

## Hints

- You do not need a special search engine. A sorted list is one place to start.
- Build the new index to one side, then switch to it in one step.

## Extra challenge

Also match the start of any word, so `ho` finds "Garden Hose". Decide how these rank against whole-term matches.
