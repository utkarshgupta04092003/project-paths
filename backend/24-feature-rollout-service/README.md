# 24. Feature Rollout Service

Build an API that turns a feature on for only some users. It helps a small team try a change safely and see who altered the setting.

**Time:** about 6–9 hours

Before you start, you should know how to build a JSON API, save records, and use a hash (a function that turns text into a repeatable number).

## What to build

- A flag is a named switch. `PUT /flags/{key}` takes `enabled` (true or false), `percentage`, and `actor` (who made the change). Return `201` for a new flag and `200` otherwise. Return `400` if `enabled` is not true or false, `percentage` is not a whole number from 0 to 100, or `actor` is blank.
- `GET /flags/{key}/evaluate?userId=...` returns `200` with `userId`, `bucket`, and `on`. The bucket is a number from 0 to 99 made only from the flag key and user ID. Different flags must group users differently.
- `on` is true only if the flag is enabled and `bucket` is below `percentage`. A blank `userId` returns `400`. An unknown flag returns `404`.
- Each change to `enabled` or `percentage` adds 1 to the flag's `version`, starting at 1. A request that changes neither adds nothing.
- `GET /flags/{key}/history` returns `200` with entries, oldest first: `version`, `enabled`, `percentage`, `actor`, and `changedAt`. Return `404` for an unknown flag.
- Simultaneous changes each get their own version, with no gaps.
- Keep flags and history after a restart. Buckets stay the same. Let tests set the current time.

## Sample data

| Item | Value |
| :--- | ---: |
| User IDs | `u001` to `u100` |
| First flag | `new-layout` |
| Second flag | `dark-mode` |
| Actor | `priya` |

## Build and check

1. Start small. At 09:00, create `new-layout`, enabled at 20, and get `201`. Evaluate all users and save the IDs that are on as list A. A should hold roughly 20 IDs (5 to 40 is reasonable). Restart and evaluate again: A is identical. A percentage of 101 returns `400`. Flag `missing` returns `404`.
2. Grow. At 10:00, set 40. Save list B. Every ID in A is in B. On users have buckets below 40, and off users 40 or higher. Send 40 again. History still has 2 entries.
3. Switch off. At 11:00, disable the flag. All 100 users are off. At 12:00, enable it at 40. The on list equals B. History shows versions 1 to 4 at 09:00, 10:00, 11:00, and 12:00.
4. Check edges. Set 0: nobody is on. Set 100: everybody is on. Set 50. Create `dark-mode` at 50. The two on lists differ. Now send ten changes to `dark-mode` together, with percentages 1 to 10. Its history holds versions 1 to 11, each once, and `new-layout` has 7.

## Hints

- Your language's built-in hash may change on every restart. Check before relying on it.
- Keep the bucket calculation separate from the percentage test.

## Extra challenge

Add per-user overrides that force a flag on or off for a test user. Decide what a disabled flag does to them, and record each override in the history.
