# 23. Decimal Results Test Kit

Build checking functions for results with decimal numbers, where tiny rounding errors are normal but real mistakes must still fail. It helps anyone testing prices, measurements or statistics.

**Time:** about 7–10 hours

Before you start, you should know floating-point numbers (the computer's approximate decimals), recursion and unit tests.

## What to build

- `check(expected, actual, abs, rel)` compares numbers, text, true/false, null, lists and maps. Defaults: `abs` 0.000001, `rel` 0. A negative or NaN tolerance gives only `bad tolerance`.
- Two ordinary numbers pass if their difference is at most the larger of `abs` and `rel` × the larger of their two sizes (ignoring signs). Otherwise report `tolerance`.
- NaN ("not a number") passes only against NaN, else `nan`. Then infinity passes only against infinity of the same sign, else `infinity`.
- Different kinds of value give `type`. Text `"5"` and `true` are not numbers. Unequal text or true/false gives `value`.
- Maps need the same keys (`missing`, `extra`). Lists need the same length (`length`, and stop there).
- Report every failure with its path, such as `rows[1].t`. No failures means pass.

## Sample cases

Use 64-bit floating point. A blank tolerance means the default.

| Case | Expected | Actual | abs | rel |
| :--- | ---: | ---: | ---: | ---: |
| 1 | 0.3 | 0.1+0.2 | | |
| 2 | 0.3 | 0.30001 | | |
| 3 | 10 | 10.25 | 0.25 | 0 |
| 4 | 10 | 9.5 | 0.25 | 0 |
| 5 | 128 | 127 | 0 | 0.0078125 |
| 6 | 127 | 128 | 0 | 0.0078125 |
| 7 | 128 | 130 | 0 | 0.0078125 |
| 8 | 0 | 0.000000001 | 0 | 0.5 |
| 9 | -0.0 | 0.0 | 0 | 0 |
| 10 | NaN | NaN | | |
| 11 | NaN | 0 | | |
| 12 | 0 | NaN | | |
| 13 | Infinity | Infinity | | |
| 14 | Infinity | -Infinity | | |
| 15 | 100 | Infinity | 0 | 0.5 |
| 16 | 5 | "5" | | |
| 17 | 1 | true | | |
| 18 | null | null | | |
| 19 | 0 | null | | |
| 20 | {a:1, b:null} | {a:1} | | |
| 21 | {a:1} | {a:1, c:2} | | |
| 22 | [1,2,3] | [1,2] | | |
| 23 | {rows:[{t:2},{t:4}]} | {rows:[{t:2},{t:4.5}]} | | |
| 24 | 1 | 1 | -1 | 0 |

## Build and check

1. Number rules: cases 1, 3, 5, 6 and 9 pass. Cases 2, 4, 7 and 8 report `tolerance`.
2. Special values and kinds: 10, 13 and 18 pass. 11 and 12 report `nan`; 14 and 15 `infinity`; 16, 17 and 19 `type`.
3. Nested values: 20 reports `b missing`, 21 `c extra`, 22 `length`, 23 `rows[1].t tolerance`. 24 gives `bad tolerance`. In total 8 pass, 15 fail and 1 is rejected.
4. Test real sums, added with a plain loop from left to right. Ten copies of 0.1 against 1 fail with `abs` 0 and pass with the default. `[10000000000000000, 1, 1, -10000000000000000]` against 2 gives 0 and fails, even with `rel` 0.5. Add the two ones first: the sum is 2 and passes with `abs` 0.

## Hints

- Handle special values before you subtract anything.
- A larger tolerance does not repair a poor calculation.

## Extra challenge

Let a test give different tolerances for chosen paths.

## Check your findings

| Shortcut | Case | Wrong result |
| :--- | ---: | ---: |
| Use `==` only | 1 | fails |
| Fail only if difference > tolerance | 12 | passes |
| Subtract infinities first | 13 | fails |
| Scale `rel` by infinity | 15 | passes |
| Scale `rel` by expected only | 6 | fails |
