# 09. File Watcher and Task Runner

Build a tool that notices file changes and runs the matching tasks. It helps developers and writers repeat builds or checks without typing them each time.

**Time:** about 22–30 hours

Before you start, you should know how to start other programs, read their exit codes, stop one that runs too long, hash files (make fingerprints), and handle timers.

## What to build

- `watcher FOLDER --config FILE` loads rules, takes a first scan without running tasks, and prints `watching FOLDER: N files`. It then scans every 500 ms. With `--step`, it scans only when you press Enter.
- A change is a created or deleted file, or different contents. Changed paths collect in a pending set, without repeats. On the first scan with no new changes, run the pending batch and clear it.
- A rule matches paths inside `folder` that end with `ends`. In config order, each matching rule runs once per batch, with its paths (relative to `FOLDER`, using `/`) sorted and added as arguments. Print `run NAME: PATHS`. Run one task at a time, without a shell, from the config's folder.
- Skip folders named in `ignore`.
- A non-zero task exit prints `rule NAME failed (exit N)`. A task over its `timeoutMs` is stopped and prints `rule NAME timed out`. Later rules still run.
- In step mode, print `scan K: C changes, P pending` before any runs. `q` then Enter quits with 1 if any task failed or timed out, otherwise 0. A bad config exits with 2.

## Sample setup

Write a tiny program, `task`: `record LABEL PATHS...` appends `LABEL PATHS` to `runs.log`; `fail` exits with 7; `sleep` waits 60 seconds. Replace `"task"` below with the words that start yours.

```json
{"ignore": ["out"], "rules": [
 {"name":"notes","folder":"src","ends":".txt","run":["task","record","notes"]},
 {"name":"docs","folder":"docs","ends":".md","run":["task","record","docs"]},
 {"name":"broken","folder":"src","ends":".bad","run":["task","fail"]},
 {"name":"slow","folder":"src","ends":".slow","run":["task","sleep"],"timeoutMs":1000}
]}
```

Save it as `watch.json`. Beside it, create `project/` with `src/a.txt`, `src/b.txt`, `docs/guide.md` and an empty `out/`.

## Build and check

1. Run `watcher project --config watch.json --step`: 3 files. Press Enter: `scan 1: 0 changes, 0 pending`. Edit `a.txt`, add `src/c.txt`, scan: 2 changes, 2 pending. Edit `guide.md`, scan: 1 changes, 3 pending. Scan again: `notes` runs with `src/a.txt src/c.txt`, then `docs` with `docs/guide.md`.
2. Delete `src/b.txt`, add `out/x.txt`, and save `a.txt` unchanged. Scan: 1 changes, 1 pending. Scan: `run notes: src/b.txt`.
3. Edit `a.txt`, add `src/x.bad` and `src/y.slow`. Scan twice. `notes` runs; `broken` fails with exit 7; `slow` times out after about 1 second. Enter `q`: exit code 1.
4. Start without `--step`: `watching project: 5 files`, and nothing runs. Use a script to add `src/n01.txt` to `src/n50.txt` at once. Each name appears exactly once in the new log lines.

## Hints

- Keep "find changes" apart from "decide when to run".
- Compare each scan with the previous one.

## Extra challenge

Add a rule option that runs rules in parallel while keeping each rule's output together.
