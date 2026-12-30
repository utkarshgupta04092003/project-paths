# 19. Resumable API Exporter

Stream a local fixture API to a resumable NDJSON export.

**Time:** about 12–17 hours

Before you start, you should know HTTP clients and file writes.

## What to build

- Follow opaque page tokens.
- Retry a synthetic rate-limit response using its retry hint and a fake clock.
- Checkpoint only confirmed output.
- Truncate uncheckpointed bytes on restart.
- Never fetch after terminal token.

## Sample fixture

Responses: start yields IDs 1,2 with token T2; T2 first returns retry after 2 seconds then IDs 3,4 with T3; T3 returns ID 5 and no token.

## Build and check

1. Fetch start and confirm two output rows and checkpoint T2.
2. When the first T2 call asks for a delay, advance the fake clock by 2 seconds, then retry. Append the returned page and simulate exit before updating the checkpoint.
3. Restart: truncate to two rows, resume T2 and complete with exactly IDs 1 through 5 once each.
4. Rerun after completion: send no request and leave five rows.

## Hints

- Store the byte offset and next cursor in the same checkpoint.

## Extra challenge

Support a summary emitted to standard error.
