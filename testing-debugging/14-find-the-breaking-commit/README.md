# 14. Find the Breaking Commit

Build a tool that finds which Git commit (saved version of the code) broke a delivery fee. It halves the list of suspects each time, so a team does not read every change.

**Time:** about 8–12 hours

Before you start, you should know basic Git (commit, branch, checkout), functions and how a script runs another program.

## What to build

- A script that creates the history below in a new throwaway repository, on branch `main`.
- A check script, kept outside that repository, for one symptom (one wrong result). Exit code (the number a program returns when it ends) 0 means good, 1 bad, and 125 "cannot test".
- A search tool. It first confirms that C1 is good and C16 is bad; otherwise it stops with a message.
- Let `lo` be the newest known good commit and `hi` the oldest known bad one. Take `mid = (lo + hi) // 2` (rounded down). If it cannot be tested, try `mid+1`, `mid−1`, `mid+2` and so on, between `lo` and `hi`. Never run a commit twice.
- Report `hi` when it follows `lo`. If only untestable commits lie between, report all of them and `hi`.
- Print each candidate and result. Refuse to start with unsaved changes. Always return to the starting branch.

## Sample history

C1 holds this code and an empty notes file.

```text
fee(weight, express):
    fee = 200
    if weight > 10: fee = fee + 100
    if express: fee = fee * 2
    return fee
```

Commits not listed here only add a line to the notes file.

| Commit | Change |
| :--- | :--- |
| C3 | rename variable `fee` to `cost` |
| C5 | put 100 in a constant `SURCHARGE` |
| C6 | `weight > 10` becomes `weight >= 10` |
| C8 | first line of the function calls a missing `loadRates()` |
| C10 | remove that call |
| C11 | swap the two `if` lines |

## A hasty tool

```text
check():
    try: ok = fee(20, true) == 600 and fee(10, false) == 200
    on error: return 1
    if ok: return 0
    return 1
find():
    lo = 1; hi = 16
    while hi - lo > 1:
        mid = (lo + hi) // 2
        checkout commit number mid
        if check() == 0: lo = mid
        else: hi = mid
    print "first bad: C" + lo
```

## Build and check

1. Create the history. Run the hasty tool: it prints `C5`.
2. Search for the symptom "`fee(20, true)` is not 600". Candidates: C8 (cannot test), C9 (cannot), C7 (good), C11 (bad), C10 (good). Answer: C11.
3. Search for "`fee(10, false)` is not 200". Candidates: C8, C9 (cannot), C7 (bad), C4 (good), C5 (good), C6 (bad). Answer: C6.
4. `git bisect run` (Git's own automatic search) with your check scripts gives the same answers, though it may test commits in another order. Then build the history again in a new repository: C10 keeps the missing call and only adds a line to the notes file, and C11 removes the call and swaps the two `if` lines. For the first symptom, both tools now list all four possible commits: C8, C9, C10 and C11.

## Hints

- An old commit that cannot run says nothing about your symptom.
- A checkout changes the files in the repository. Where is your check script?

## Extra challenge

Make the check flaky (randomly wrong), rerun each candidate three times and report disagreements.

## Check your findings

| Use of the hasty tool | Right | Wrong |
| :--- | ---: | ---: |
| Check only `fee(20, true)` | C11 | C7 |
| Check only `fee(5, false) == 200` | C16 is good, stop | C7 |
| As written | two separate answers | one mixed answer |
| Branch afterwards | `main` | an old commit |

The causes: an error counts as bad, two symptoms share one check, it prints `lo` and not `hi`, the ends are never tested and it never returns to `main`.
