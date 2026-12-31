# 13. Private Data Retention Job

Build a cleanup job that removes old private details from a help desk. It helps the desk keep data only as long as its rules allow.

**Time:** about 8–11 hours

Before you start, you should know date arithmetic, time zones, and reading and writing files or a small database.

Use only the made-up tickets below, on your own computer.

## What to build

- Each ticket has an ID, class, name, message, optional attachment file and closing time. Open tickets are never purged (stripped of private details).
- A closed ticket is due when its age reaches its class limit: `general` 30 days, `bug` 90, `billing` 180. Age is today's date minus the UTC date of closing. UTC is the shared world time.
- A hold blocks purging while today is on or before its end date. `forever` never ends.
- An erasure request (the customer asked for removal) makes a closed `general` or `bug` ticket due at once. It does not shorten billing limits or beat a hold.
- Purging removes name, message and attachment. It keeps ID, class and closing time, and adds the purge date. Purged tickets are never counted again.
- You supply today's date to the job. A dry run changes nothing and prints each ticket as `due-age`, `due-request`, `open`, `held` or `young`, checked in that priority: open, held, due-age, due-request, young.
- The job log holds only a run ID, date and purge counts per class.
- Purge one ticket at a time, in ID order. If a run stops partway, the next run finishes safely.

## Sample tickets

Times ending `Z` are UTC. Put `secret-` plus the ID in each name and message. T01, T06, T09 and T12 have an attachment.

| ID | Class | Closed | Hold until | Erasure |
| :--- | ---: | ---: | ---: | ---: |
| T01 | general | 2026-03-01T10:00Z | | |
| T02 | general | 2026-03-02T23:59Z | | |
| T03 | general | 2026-03-03T00:00Z | | |
| T04 | general | 2026-03-03T01:00+05:30 | | |
| T05 | general | open | | |
| T06 | general | 2026-02-01T09:00Z | forever | |
| T07 | general | 2026-02-01T09:00Z | 2026-04-01 | |
| T08 | general | 2026-02-01T09:00Z | 2026-03-31 | |
| T09 | bug | 2026-01-01T09:00Z | | |
| T10 | bug | 2026-01-02T09:00Z | | |
| T11 | bug | 2026-03-30T09:00Z | | yes |
| T12 | billing | 2025-10-03T09:00Z | | |
| T13 | billing | 2025-10-04T09:00Z | | |
| T14 | billing | 2026-03-01T09:00Z | | yes |
| T15 | general | 2026-03-30T09:00Z | forever | yes |
| T16 | general | open | | yes |
| T17 | general | 2026-03-25T09:00Z | | |

## Build and check

1. Dry run for 2026-04-01: `due-age` T01, T02, T04, T08, T09, T12; `due-request` T11; `open` T05, T16; `held` T06, T07, T15; the other five are `young`. Nothing changes.
2. Run it: 7 purged (general 4, bug 2, billing 1). Run again: 0. No purged ticket's `secret-` text remains in records, attachments or the log.
3. Reset. Add a test switch that stops the run just after deleting T09's attachment, before updating T09. Run, then run normally. T01, T02, T04 and T08 were already purged; the second run purges exactly T09, T11 and T12.
4. Run for 2026-04-02: exactly T03, T07, T10 and T13 are purged. Run again: 0. Six tickets keep their details, and only T06 still has an attachment.

## Hints

- Deleting a file that is already gone should count as success.
- Decide with one function, used by both dry run and real run.

## Extra challenge

Plan how your rules would apply when an old backup is restored, and test it.
