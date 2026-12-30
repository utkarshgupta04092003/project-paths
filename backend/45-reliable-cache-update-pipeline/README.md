# 45. Reliable Cache Update Pipeline

Build a book service with a fast cached copy that catches up after failures. It helps readers of a library site see correct titles without loading the main database each time.

**Time:** about 12–18 hours

Before you start, you should know how a cache (a second, faster copy of data) works, how a message queue passes work to a background process, and how to run that process separately.

## What to build

- `PUT /books/{id}` takes a non-blank `title`. A new book returns `201` at revision 1. An existing book returns `200`; a different title adds 1 to the revision, while the same title changes nothing. Both return `id`, `title`, and `revision`. A blank title returns `400`.
- Save each real change and its message (`bookId`, `revision`, `title`) together, so neither exists without the other.
- An updater process applies messages to the cache. It applies one only if its revision is higher than the cached one. It then removes the message, whether applied or not.
- `GET /books/{id}` reads the source database. `GET /cache/books/{id}` reads only the cache. Both return `200` with the book or `404`.
- `GET /pipeline` returns `200` with `pending`, the number of waiting messages.
- `POST /cache/repair` compares every source book with the cache and fixes missing or older entries. Return `200` with `checked` and `fixed`.
- Keep the source, queue, and cache after restarts. The cache is stored apart from the source. Simultaneous edits must get different revisions.

## Sample books and test controls

Give yourself a way to stop the updater, add a message to the queue by hand, and delete waiting messages.

| Book | Titles, in order of use |
| :--- | ---: |
| `b1` | Draft title, Final title, Second edition, Third edition |
| `b2` | Atlas, then T1–T10 |

## Build and check

Where the updater is running, wait until `pending` is 0 before reading the cache.

1. Publish. With the updater running, create `b1` as `Draft title` (`201`, revision 1). Change it to `Final title` (`200`, revision 2). The cache shows the same. Send `Final title` again: still revision 2. A blank title gets `400`.
2. Fall behind. Stop the updater and save `Second edition` (revision 3). The cache still shows `Final title`, and `pending` is 1. Start the updater. The cache shows revision 3.
3. Send old news. Add `b1`, revision 2, `Final title` to the queue by hand. After it is consumed, the cache still shows `Second edition`, revision 3.
4. Lose messages. Stop the updater. Save `Third edition` for `b1` and create `b2` as `Atlas`. Delete both waiting messages and start the updater. Cached `b1` is still revision 3, and cached `b2` is `404`. Repair returns `checked` 2, `fixed` 2. Both now match the source. Repair again: `fixed` 0. Then send titles T1–T10 to `b2` at once. The revisions returned are 2–11, each once. After catch-up, source and cache agree at revision 11.

## Hints

- Ask what happens if the process stops after saving the book but before queuing the message.
- The same message may arrive twice. The revision rule can make that harmless.

## Extra challenge

Add authors. Renaming an author must update every cached book that shows that author's name.
