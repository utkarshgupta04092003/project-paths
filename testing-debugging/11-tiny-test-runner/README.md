# 11. Tiny Test Runner

Build a test runner: a program that finds test functions, runs them and reports what happened. You learn what your usual testing tool does for you, and why one bad test must not spoil the others.

**Time:** about 7–10 hours

Before you start, you should know functions, lists and error handling.

## What to build

- Find tests: functions whose names start with `test_`. Capitals matter. If your language cannot list functions, keep a table of names and functions.
- Run them in character-code order, where digits come before capitals and capitals before small letters.
- Run `setup` before each test. If it succeeds, run `teardown` after that test, even when the test fails. If it fails, skip the test.
- Give each test one result: `pass`; `fail` (an `expect` check was false); or `error` (any other error, also from `setup` or `teardown`). A `teardown` error turns a pass into `error` and leaves other results alone. One bad test never stops the run.
- A filter word keeps only tests whose names contain it.
- Return exit status (the number a program hands back when it ends) 0 if all pass, 1 for any `fail` or `error`, 2 if no test was selected.
- Print one line per test, then totals. Also save the same results as structured data, such as JSON.

## Sample suite and a classmate's runner

`expect x` stops with a special "check failed" error when `x` is false.

```text
items = empty list
log = ""
setup():          items = empty list; log = log + "S"
teardown():       log = log + "T"
total():          return sum of items
test_last():      add 4 to items; expect total() == 4
test_add():       add 2 to items; expect total() == 2
test_2():         expect 2 + 2 == 5
my_test_helper(): expect false
test_crash():     stop with error "disk full"
test_10():        expect 3 * 3 == 9
test_Zero():      expect total() == 0

run(suite, word):
    names = names of functions in suite that contain "test_"
    if word is given: keep names containing word
    sort names, ignoring capitals
    suite.setup()
    passed = 0; failed = 0
    for name in names:
        try:
            suite[name]()
            suite.teardown()
            passed = passed + 1
        on any error:
            failed = failed + 1
    if failed > 0: return 1
    return 0
```

## Build and check

1. Type both. Run the classmate's runner: 2 pass, 5 fail, status 1, and `log` is `STT`.
2. Write your own runner. It finds 6 tests in this order: `test_10`, `test_2`, `test_Zero`, `test_add`, `test_crash`, `test_last`. Results: 4 pass, 1 fail (`test_2`), 1 error (`test_crash`), status 1, and `log` is `ST` six times.
3. Filter by `add`: one pass, status 0. Filter by `zzz`: no tests, status 2.
4. Make `teardown` raise after writing `T`: 0 pass, 1 fail, 5 errors. Restore it and make `setup` raise after writing `S`: 6 errors, no test body runs, and `log` is `SSSSSS`.

## Hints

- Test your runner with tiny suites whose right report you already know.
- Keep "run one test" separate from "run the whole list".

## Extra challenge

Add a time limit for each test, and report a test that never ends without stopping the run.

## Check your findings

| What to look at in the classmate's runner | Right | Wrong |
| :--- | ---: | ---: |
| `my_test_helper` | not a test | runs and fails |
| Place of `test_Zero` | third | last |
| `test_last` | pass | fail |
| `log` after `test_2` fails | has its `T` | no `T` |
| `test_crash` | `error` | counted as failed |
| Filter `zzz` | status 2 | status 0 |

The causes: it matches the name anywhere, ignores capitals when sorting, runs `setup` only once, skips `teardown` after a failure, has no `error` result and never checks for an empty selection.
