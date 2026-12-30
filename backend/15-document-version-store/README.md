# 15. Document Version Store

Build an API that keeps every saved version of a note. It helps a volunteer team undo mistakes without losing history.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, store records that belong to other records, and think about two users saving at once.

## What to build

- `POST /documents` takes `text` and returns `201` with `documentId`, `revisionId`, `version` 1 and `text`. A **revision** is one saved copy that never changes. Every revision ID is unique across all documents.
- `POST /documents/{documentId}/revisions` takes `text` and `baseVersion`, the version the writer last read. It adds the next version and returns `201`.
- `POST /documents/{documentId}/restore` takes `revisionId` and `baseVersion`. It returns `201` with a new revision that copies the old text and has `restoredFrom` set to the old ID.
- `GET /documents/{documentId}` returns `200` with the current revision. `GET .../revisions` returns `200` with all revisions, oldest first. `GET .../revisions/{revisionId}` returns `200` with one.
- Return `404` for an unknown document, or a revision that is not part of it. Return `400` if `text` is not 1–10,000 characters, or a required field is missing or of the wrong type.
- For saves and restores, check `404`, then `400`, then whether `baseVersion` is current. If it is not, return `409` with `currentVersion`.
- If the new text equals the current text, return `200` with the current revision and add nothing.
- Keep all revisions after a restart.

## Sample notes

| Note | Version | Text |
| :--- | ---: | ---: |
| Meeting | 1 | `Draft: meet at 10.` |
| Meeting | 2 | `Revised: meet at 11.` |
| Meeting | 3 | `Final: meet at 11 in Room 4.` |
| Packing | 1 | `Bring cups.` |

## Build and check

1. Save history. Create Meeting, then save versions 2 and 3. A read shows version 3. Fetch each of the three revisions by ID and compare its text. Create Packing.
2. Restore. Restore the Draft revision with `baseVersion` 3. Get `201`, version 4, the Draft text and the correct `restoredFrom`. The list holds four revisions, and the first three are unchanged.
3. Reject mistakes. Read Packing's revision ID through Meeting's path and get `404`. Restoring it into Meeting also gets `404`. Save new text with `baseVersion` 3 and get `409` with `currentVersion` 4. Save the Draft text with `baseVersion` 4 and get `200`, still version 4. Empty text returns `400`.
4. Save together. At once, send `Phone edit` and `Laptop edit`, both with `baseVersion` 4. One gets `201` as version 5. The other gets `409` with `currentVersion` 5. Restart. There are five revisions, and the winning text is current.

## Hints

- A restore moves history forward. It never removes anything.
- The version check and the new revision must happen as one change.

## Extra challenge

Show which lines were added or removed between any two revisions of one document.
