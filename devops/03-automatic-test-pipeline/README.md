# 03. Automatic Test Pipeline

Build a pipeline (a chain of automatic steps) that tests and packages code whenever it is pushed (sent to a shared copy of the project). It stops broken code from becoming a release.

**Time:** about 7–10 hours

Before you start, you should know how to commit and push with a version-control tool, write automated tests, and run a command from a script.

## What to build

- A push to a second repository on your own computer starts a run. Use a hook (a script the tool runs on an event) or a local pipeline server.
- Each run works in a clean copy of the pushed commit, never in your working folder.
- Stages run in order: **check** (parse or compile every source file), **test**, **package** (make one file named with the commit ID), **smoke** (start the package and call it), **publish** (copy it into a `releases` folder).
- After a failed stage, all later stages are **skipped** and the run is failed.
- Each run saves a report: run number, commit ID, each stage's result and the overall result.
- Runs happen one at a time, in push order. Numbers and reports survive a restart.

## Sample app and cases

`GET /health` returns 200. `GET /price?qty=Q&unit=U` returns `{"total": n}`, in whole cents. Q must be a whole number from 1 to 100, and U from 1 to 100000. The total is Q × U. When Q is 10 or more, subtract one tenth of it, rounded down.

| Q and U | Status | Total |
| :--- | ---: | ---: |
| 1 and 250 | 200 | 250 |
| 9 and 250 | 200 | 2250 |
| 10 and 250 | 200 | 2250 |
| 10 and 199 | 200 | 1791 |
| 11 and 199 | 200 | 1971 |
| 0 and 250 | 400 | none |
| 101 and 250 | 400 | none |
| 2 and `abc` | 400 | none |
| no Q, 250 | 400 | none |

Tests cover every row. The smoke stage checks `/health` and the 10 and 250 row.

## Build and check

1. Push the good app. Run 1 passes all five stages, and `releases` holds one package.
2. Change "10 or more" to "more than 10", commit and push. Run 2 passes check, fails test (10 and 250 gives 2500), and skips the other three. `releases` still holds one package.
3. Add a syntax error, commit and push. Run 3 fails check and skips four stages. Fix both faults, commit, then reintroduce the discount bug without committing it, and push. Run 4 passes, because only committed code is tested. There are two packages. Undo the uncommitted bug.
4. Make two small harmless commits and push each one right after the other. Runs 5 and 6 run in order, each with its own commit ID. Restart your computer or pipeline server, then push one more commit. It is run 7, and `releases` holds five packages.

## Hints

- Ask what the pipeline needs that only exists on your machine today.
- The smoke test should start the packaged file, not the source folder.
- Stop the smoke test's app even when its check fails.

## Extra challenge

Cache downloaded dependencies (outside code your app needs) between runs, and show the time saved.
