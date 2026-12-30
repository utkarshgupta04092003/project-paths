# 12. JSON Selector CLI

Extract typed values from JSON in shell scripts.

**Time:** about 6–9 hours

Before you start, you should know nested maps and lists.

## What to build

- Support dot fields and zero-based [index] steps.
- Print selected values in JSON.
- Distinguish missing values from null.
- Reject malformed paths before reading data.

## Sample fixture

Document: {"team":{"members":[{"name":"Ari"},{"name":"Jo","active":null}],"count":2}}.

## Build and check

1. Select team.members[1].name and print the JSON string "Jo".
2. Select team.members[1].active and print null with status 0.
3. Select team.members[0].active: write no data and return status 1.
4. Select team.members[foo]: report invalid path with status 2.

## Hints

- Represent members and indexes as different step types.

## Extra challenge

Add bracket notation for field names containing a period.
