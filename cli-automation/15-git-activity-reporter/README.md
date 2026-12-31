# 15. Git Activity Reporter

Build a tool that reports who changed what in a Git repository (a folder with saved history) between two dates. It helps a team write a fair summary of its work.

**Time:** about 9–13 hours

Before you start, you should know commits, branches and merges in Git, and how to run another program and read its output.

## What to build

- `gitreport REPO --from DATE --to DATE [--aliases FILE] [--merges]` covers commits reachable from the current branch.
- Filter by **author date** converted to UTC. `--from` 00:00 is included; `--to` 00:00 is excluded.
- Alias lines are `email = Name`; match email ignoring case. Other authors keep their commit name.
- Skip merge commits (two parents) unless `--merges`. Merges add no lines. Count added and removed lines; binary files count 0.
- Print `NAME: C commits, +A -R, D days`, where days are distinct UTC author dates. Sort by commits, most first, then name. End with `Total: C commits, +A -R`. Keep these words even for 1.
- Ask Git for a fixed format, not its normal screen text, and run it without a shell.
- Exit with 0 for success, including no commits; 2 for a bad date, `--from` not before `--to`, or a bad alias file; 3 if `REPO` is not a repository or Git fails.

## Sample history

Write a script that builds a new repository on branch `main`, with `core.autocrlf` and `commit.gpgsign` set to `false`. For each row set the author and committer name, email and date (Git has `GIT_AUTHOR_NAME`-style variables). Each new line is unique and ends with LF.

Authors: Ada = `Ada Moss <ada@example.test>`, Home = `ada.m <ADA@home.test>`, Bo = `Bo Reyes <bo@example.test>`, Cy = `Cy Lund <cy@example.test>`, Dee = `Dee Park <dee@example.test>`.

| # | Author | Author date (2030) | Change |
| :--- | ---: | ---: | ---: |
| 1 | Ada | 05-01T09:00Z | new `a.txt`, 3 lines |
| 2 | Home | 05-02T10:00Z | add 2 lines to `a.txt` |
| 3 | Bo | 05-02T11:00Z | new `b.txt`, 4 lines |
| 4 | Cy | 04-30T23:59Z | new `c.txt`, 1 line |
| 5 | Cy | 05-01T00:00Z | add 1 line to `c.txt` |
| 6 | Bo | 05-04T01:00+05:30 | delete 2 lines of `b.txt` |
| 7 | Dee | 05-03T12:00Z | on new branch `feature`: new `d.txt`, 5 lines |
| 8 | Ada | 05-03T13:00Z | on `main`: replace 1 line of `a.txt` |
| 9 | Ada | 05-03T14:00Z | merge `feature` with a merge commit (`--no-ff`) |
| 10 | Bo | 05-04T00:00Z | add 1 line to `b.txt` |
| 11 | Cy | 05-02T08:00Z | new `pic.bin` with a zero byte; committer date 05-09 |
| 12 | Bo | 05-02T12:00Z | on unmerged branch `scratch`: new `e.txt`, 9 lines |

Switch back to `main`. The alias file holds `ada@home.test = Ada Moss`.

## Build and check

1. Run from `2030-05-01` to `2030-05-04` with aliases:

   ```text
   Ada Moss: 3 commits, +6 -1, 3 days
   Bo Reyes: 2 commits, +4 -2, 2 days
   Cy Lund: 2 commits, +1 -0, 2 days
   Dee Park: 1 commits, +5 -0, 1 days
   Total: 8 commits, +16 -3
   ```

2. Add `--merges`: Ada has 4 commits, total 9; line counts do not change.
3. Remove `--merges` and use `--to 2030-05-05`: Bo has `3 commits, +5 -2, 3 days`, listed after Ada. Without aliases, `ada.m` appears separately with 1 commit and `+2 -0`.
4. A range in 2031 prints only `Total: 0 commits, +0 -0`, as does a repository with no commits. Equal dates exit with 2; an ordinary folder outside any repository exits with 3.

## Hints

- First turn Git's output into a list of commit records.
- Git's own date filters use committer dates.

## Extra challenge

Add a list of the five most often changed files.
