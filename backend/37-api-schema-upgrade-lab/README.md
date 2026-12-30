# 37. API Schema Upgrade Lab

Upgrade a small people API to a new record format without breaking old apps. It helps a club add nicknames while some members still use the old app.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, change the shape of stored data (a migration), and keep two versions of your code.

## What to build

First build version 1, which stores only `id` and `name`. Keep a copy of it. Then build version 2, which serves both formats from the same saved records.

- `GET /v1/people/{id}` returns `200` with exactly `id` and `name`. `PUT` on that path takes `name`, saves it, and returns the same two fields. It ignores extra fields and never changes a nickname.
- An upgrade command adds room for an optional nickname. It keeps all records, and running it twice does no harm. Version 1 must still work on the upgraded data.
- `GET /v2/people/{id}` returns `200` with `id`, `displayName`, `nickname`, and `label`. `displayName` is the saved name. `label` is the nickname, or the display name when the nickname is `null`. Old rows have a `null` nickname.
- `PUT /v2/people/{id}` takes a required `displayName` and an optional `nickname`, and returns `200` in the version 2 format. A missing `nickname` keeps the old one. `null` removes it.
- A missing or blank name, or a blank nickname, returns `400` and changes nothing. Spaces alone count as blank. An unknown ID returns `404`.

## Sample records

Load these into version 1's storage with a script.

| ID | Name |
| :--- | ---: |
| p1 | Mira Solan |
| p2 | Tomas Reed |

## Build and check

1. Start old. Run version 1 and load both records. Read p1: `id` p1 and `name` Mira Solan. An ID of p9 returns `404`.
2. Upgrade. Run the upgrade twice and start version 2. The version 1 reply for p1 is unchanged. The version 2 reply has `displayName` Mira Solan, `nickname` `null`, and `label` Mira Solan.
3. Mix clients. With version 2, set p1's nickname to Mimi. With version 1, rename p1 to Mira Vale. Version 2 shows Mira Vale, Mimi, and label Mimi. A version 2 update with only `displayName` Mira Vale keeps Mimi. Sending `nickname` `null` makes the label Mira Vale. Set Mimi again. A blank nickname returns `400`, as does a blank version 1 name.
4. Go back and forward. Stop version 2 and run your saved version 1. It reads Mira Vale; rename p1 to Mira Moss. Restart version 2: it shows Mira Moss with nickname Mimi. Now send together for p2: a version 1 name `Tom R`, and a version 2 update with `displayName` `Tomas R` and `nickname` `Tom`. Both return `200`. The nickname is `Tom`, and the name is one of the two sent.

## Hints

- Think about what old code does with a column or field it has never heard of.
- "Not sent" and "sent as `null`" mean different things here.
- An update that rewrites the whole record can erase what it did not receive.

## Extra challenge

Count requests to each version, so you can tell when version 1 is safe to retire.
