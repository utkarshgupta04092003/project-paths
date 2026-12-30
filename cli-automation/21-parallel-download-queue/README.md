# 21. Parallel Download Queue

Fetch a fixed list of files from a local fixture server.

**Time:** about 13–18 hours

Before you start, you should know HTTP, files and concurrent tasks.

## What to build

- Allow at most two active transfers.
- Retry temporary errors once.
- Publish complete files via rename.
- Show final results in input order.

## Sample fixture

Queue A,B,C,D. Server holds A and B behind fixture gates; C returns a temporary error then succeeds; D always returns a permanent missing result. Use trivial bodies named for each file.

## Build and check

1. Start and observe only A and B active until a gate opens.
2. Complete B then A; confirm C and D start and there were never more than two active transfers.
3. Finish C after its retry and see D reported missing. Only A,B,C final files exist.
4. List statuses in A,B,C,D order regardless of completion order.

## Hints

- Separate scheduling, transfer state and output publication.

## Extra challenge

Resume after a partial transfer using a standard server range response.
