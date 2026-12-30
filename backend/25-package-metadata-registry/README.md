# 25. Package Metadata Registry

Build a small registry that stores package versions and picks the best one for a requested range. It helps developers share code without surprise changes.

**Time:** about 6–9 hours

Before you start, you should know how to build a JSON API, check text against a pattern, encode characters in a URL, and save unique records.

## What to build

- `PUT /packages/{name}/versions/{version}` takes a `description`. Return `201` for a new version. A version is three whole numbers joined by dots, without extra leading zeros. Return `400` for any other form, a blank description, or a name with anything besides lowercase letters, digits, and hyphens.
- A published version never changes. Publishing it again with the same description returns `200`. A different description returns `409` (conflict). If two different first publishes arrive together, one gets `201` and the other `409`.
- `GET /packages/{name}/versions` returns `200` with all versions, lowest first. Compare the three parts as numbers, left to right.
- `GET /packages/{name}/versions/{version}` returns `200` with `name`, `version`, and `description`.
- `GET /packages/{name}/resolve?range=...` returns `200` with the highest matching `version`. A range is an exact version, `1.x` (first number is 1), `1.2.x` (first two are 1 and 2), or `>=1.2.0` (that version or higher). Any numbers may be used. Return `400` for other forms.
- Return `404` for an unknown package or version. If a known package has no match, return `404` with `error` set to `no_match`.
- Keep everything after a restart.

## Sample versions

Publish them in this order.

| Package | Version | Description |
| :--- | ---: | ---: |
| shelf | 1.2.0 | Adds sorting |
| shelf | 2.0.0 | New item format |
| shelf | 1.0.0 | First release |
| shelf | 1.10.0 | Adds search |

## Build and check

1. Publish and list. Publish the first three rows and get `201` each time. The list is 1.0.0, 1.2.0, 2.0.0. Publishing version `1.2` returns `400`. Listing package `lamp` returns `404`.
2. Resolve. `1.x` gives 1.2.0. `1.0.x` gives 1.0.0. `>=1.2.0` gives 2.0.0. `2.0.0` gives 2.0.0. `3.x` returns `404` `no_match`. `latest` returns `400`.
3. Protect history. Publish 1.2.0 with `Adds sorting` and get `200`. Publish it with `Changed` and get `409`. Reading 1.2.0 still shows `Adds sorting`.
4. Order by number. Publish 1.10.0. The list is 1.0.0, 1.2.0, 1.10.0, 2.0.0. `1.x` gives 1.10.0 and `1.2.x` gives 1.2.0. At the same time, publish 1.3.0 twice with different descriptions. One gets `201` and one `409`. Restart. The list is 1.0.0, 1.2.0, 1.3.0, 1.10.0, 2.0.0, and `1.x` still gives 1.10.0.

## Hints

- Sorting version text alphabetically puts some versions in the wrong place.
- Let the store itself refuse a duplicate, rather than only checking first.

## Extra challenge

Let a publisher withdraw a version. Ranges should skip it, but an exact request should still find it and say that it was withdrawn.
