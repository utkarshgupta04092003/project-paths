# 13. CI Matrix and Cache Lab

Build a runner that tests one project under several combinations of settings and reuses installed dependencies (outside code a project needs). It helps a team get the same answers with less repeated work.

**Time:** about 10–14 hours

Before you start, you should know how to run scripts as separate processes, compute a checksum (a short fingerprint of data), and copy folders in code.

## What to build

- A matrix (every combination of two or more lists) is read from a file: platforms `P`, `Q` and runtimes `1`, `2`, `3`, without `P-3`. A platform is only a label here; one computer runs every job.
- At most 2 jobs run at once. One failure does not stop the others.
- Each job starts in an empty folder, installs, then tests. Your pretend installer writes one file per package and one line per package to an install log. A version `broken` makes it fail; tests are then skipped.
- A package line is `name version` with an optional platform. Without one, it applies to all.
- The cache key is built from the platform, runtime and the package lines that apply to that job. Comments and line order do not matter.
- A cache hit (the key is already stored) restores the files without installing. Save only complete, successful installs. A damaged entry counts as a miss and is replaced.
- Tests run after every cache hit or successful install, taking 2 seconds. A job fails its test if `faults.txt` names it.
- Failure of `Q-3` is allowed. Any other failed job fails the run. The report lists jobs in order with hit or miss, install and test results.

## Sample files

`deps.lock`:

```text
alpha 1.0
beta 2.1
gamma 0.9
delta 3.0
epsilon 1.4
zeta 5.0
eta 1.1
theta 2.0
iota 1.0
kappa 4.2
pathfix 1.0 P
winshim 1.0 Q
winpipe 2.0 Q
```

`faults.txt` holds `Q-2` and `Q-3`, one per line.

## Build and check

1. A `plan` command lists `P-1`, `P-2`, `Q-1`, `Q-2`, `Q-3`. Run with an empty cache: 5 misses and 58 install log lines. `Q-2` and `Q-3` fail, so the run fails. Job start and end records never show more than 2 running.
2. Remove `Q-2` from the faults. Run: 5 hits, no new log lines, `Q-3` still fails, and the run passes. Add a comment line and reorder packages: still 5 hits.
3. Change `winshim` to `1.1`: `P` jobs hit, three `Q` jobs miss, 36 new log lines. Change `beta` to `2.2`: 5 misses, 58 new lines. Change `beta` back to `2.1`: 5 hits.
4. Change `pathfix`'s version to `broken`: both `P` jobs fail to install, `Q` jobs hit, and the run fails. Run again: `P` still misses. Restore `1.0`: 5 hits. Edit one file in the `P-1` cache entry: `P-1` misses and adds 11 lines, others hit. Finally add `Q-2` to the faults: 5 hits, but the run fails.

## Hints

- Turn the relevant lines into one standard form before making the fingerprint.
- What if the computer stops halfway through saving a cache entry?
- Two jobs write to the install log at the same time.

## Extra challenge

Let a new key start from the most similar old entry and install only what changed.
