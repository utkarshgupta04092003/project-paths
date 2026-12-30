# 19. Preview Per Change

Start a reproducible local preview for an open change and clean it up on close.

**Time:** about 12–17 hours

Before you start, you should know container starts and routing.

## What to build

- Use numeric change IDs to name previews.
- Replace the revision for the same ID without affecting others.
- Make duplicate events safe.
- Remove routes and environments on close.

## Sample fixture

Replay open 7/r1, open 9/r3, update 7/r2, duplicate update 7/r2, close 7 and duplicate close 7. Each app reports its revision.

## Build and check

1. Open both previews and observe 7→r1, 9→r3.
2. Update 7 and see r2 while 9 still returns r3.
3. Replay the update and confirm two active environments, each with one route.
4. Replay both close events and see only 9/r3 remains and route 7 returns unavailable.

## Hints

- Derive resource names from immutable change IDs.

## Extra challenge

Add expiration using a fixture clock and protect actively used previews.
