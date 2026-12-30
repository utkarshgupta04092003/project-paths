# 27. Public Dataset Snapshot Service

Build an API that publishes fixed, named versions of a dataset and shows what changed between them. It helps people who reuse public lists trust that old versions stay the same.

**Time:** about 6–9 hours

Before you start, you should know how to build a JSON API, store lists of records, and compare two lists by ID.

## What to build

- `PUT /datasets/{dataset}/versions/{version}` takes `rows`. Each row has `id`, `name`, and `capacity` (a whole number of 0 or more). Return `201` for a new version. Return `400`, saving nothing, for a missing or repeated ID, a blank name, or a bad capacity. An empty list is valid.
- A published version cannot change. The same rows again, in any order, return `200`. Different rows return `409` (conflict). If two different first publishes arrive together, one gets `201` and the other `409`.
- `GET /datasets/{dataset}/versions/{version}` returns `200` with `rows` sorted by ID.
- `GET /datasets/{dataset}/versions` returns `200` with each version's `version` and `rowCount`, in publish order.
- `GET /datasets/{dataset}/diff?from=A&to=B` returns `200` with `added`, `removed`, and `changed`, each sorted by ID. Added and removed hold rows. Each changed entry holds `id`, `before`, and `after`. Comparing a version with itself gives three empty lists.
- Return `400` if `from` or `to` is missing. Return `404` for an unknown dataset or version.
- Keep versions after a restart.

## Sample versions

Use the dataset name `places`.

| Version | ID | Name | Capacity |
| :--- | ---: | ---: | ---: |
| v1 | p1 | Park | 500 |
| v1 | p2 | Hall | 200 |
| v2 | p1 | Park | 500 |
| v2 | p2 | Town Hall | 200 |
| v2 | p3 | Library | 80 |
| v3 | p2 | Town Hall | 250 |
| v3 | p3 | Library | 80 |

## Build and check

1. Publish once. Publish v1 and get `201`. Fetch p1 and p2 back. Version `v9` returns `404`. Publishing a `bad` version with two p1 rows returns `400`, and fetching it returns `404`.
2. Compare. Publish v2. From v1 to v2, p3 is added, nothing is removed, and p2 changes its name from Hall to Town Hall.
3. Protect old versions. Publish the v2 rows under the name v1 and get `409`. v1 still has Park and Hall. Publish the original v1 rows in reverse order and get `200`.
4. Remove and restart. Publish v3. From v2 to v3, p1 is removed and p2's capacity goes from 200 to 250. From v1 to v3, p3 is added, p1 is removed, and p2 goes from Hall, 200 to Town Hall, 250. From v3 to v1, p1 is added, p3 is removed, and p2's values are reversed. Restart. The version list shows v1 with 2 rows, v2 with 3, and v3 with 2.

## Hints

- Match rows by ID. A renamed row is one change, not a removal and an addition.
- Decide what "same rows" means before writing the check.

## Extra challenge

Let the owner mark one version as `current` without changing any version. Offer a path that always reads the current one.
