# 11. Tiny Test Runner

Build a runner that executes named test functions and reports machine-readable outcomes.

**Time:** about 5–8 hours

Before you start, you should know functions and error handling.

## What to build

- Discover functions beginning test_.
- Run in lexical name order.
- Keep going after assertions and unexpected errors.
- Return exit status 1 if any test fails and 0 if all pass.

## Sample fixture

Provide helper plus tests test_a_pass returning successfully, test_b_fail asserting 4=5, test_c_error throwing a fixture error. Keep helper out of discovery.

## Build and check

1. Discover three entries and list them alphabetically.
2. Run all and report one pass, one assertion failure, one runtime error.
3. Filter to test_a_pass and return status 0 with one result.
4. Run unfiltered again and verify status 1 with stable names and failure categories.

## Hints

- Catch errors around one selected test at a time.

## Extra challenge

Export a second output format usable by CI.
