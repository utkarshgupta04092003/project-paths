# 10. Mutation Testing Tool

Build a tool that makes small changes to a program and sees whether its tests notice. It shows developers where a passing test suite is weak.

**Time:** about 28–40 hours

Before you start, you should know parsing (turning text into structured data), writing a simple interpreter (code that runs those statements), unit testing and file handling.

## What to build

- Read programs in the tiny language below, and tests made of inputs and one expected result. Reject a bad line with its line number.
- Run the original first. If any test fails, stop without mutating.
- A mutant is a copy with one change. Test each on fresh values. It is **killed** if any test gets a different result or a runtime error (unknown name or division by zero). Otherwise it **survives**.
- List each mutant's ID, line, old and new text, status and first test that killed it.
- Let the user mark a survivor as equivalent (no input can reveal it), with a reason. Keep marks after restart, and discard them if the program changes.
- The same files must give the same IDs and report.

## Language and mutation rules

A header names the inputs. Then each line is `set x = A OP B`, `if C CMP D then` followed by a `set` or `return`, or `return V`. Values are names or non-negative numbers. `OP` is `+ - * /`; division rounds down. `CMP` is `< <= > >= == !=`. Lines run from top to bottom until `return`.

Apply changes by line, left to right. Replace `<` with `<=`, `>=`; `<=` with `<`, `>`; `>` with `>=`, `<=`; `>=` with `>`, `<`; and swap `==` with `!=`. Swap `+` with `-`, and `*` with `/`. Change number n to n+1, then n−1 if n is above 0. Last, delete the whole line if it starts with `if` or `set`.

## Sample program and tests

```text
1 inputs weight express
2 set price = 500 + 0
3 if weight > 10 then set price = price + 300
4 if weight > 30 then return 0
5 if express == 1 then set price = price * 2
6 if price > 1000 then set price = price - 100
7 return price
```

The line numbers are for reference and are not part of the file.

| Test | weight | express | Expected |
| :--- | ---: | ---: | ---: |
| W1 | 5 | 0 | 500 |
| W2 | 20 | 0 | 800 |
| W3 | 40 | 0 | 0 |
| W4 | 5 | 1 | 1000 |

## Build and check

1. Build the parser and interpreter. All four tests pass. Change W2 to expect 801 and confirm that the tool stops, then restore it.
2. Generate mutants. Lines 2–6 give 5, 8, 6, 7 and 8, for 34 total. Line 7 gives none.
3. Run them: 22 are killed and 12 survive.
4. Add your own tests until 32 are killed. Mark the last two as equivalent with reasons. Restart and check that the marks remain.

## Hints

- Change your structured form, not raw text, and never change the original.
- For each survivor, find an input that takes a different path or changes a value.
- Ask which values `price` can really have.

## Check your findings

The 12 survivors and useful extra tests:

| Surviving change | Input (weight, express) | Original | Mutant |
| :--- | ---: | ---: | ---: |
| Line 3 `>=`, or 10 to 9 | (10,0) | 500 | 800 |
| Line 3, 10 to 11 | (11,0) | 800 | 500 |
| Line 4 `>=`, or 30 to 29 | (30,0) | 800 | 0 |
| Line 4, 30 to 31 | (31,0) | 0 | 800 |
| Line 6 `-` to `+` | (20,1) | 1500 | 1700 |
| Line 6, 100 to 101 | (20,1) | 1500 | 1499 |
| Line 6, 100 to 99 | (20,1) | 1500 | 1501 |
| Line 6 deleted | (20,1) | 1500 | 1600 |

The two equivalent mutants are `500 - 0` on line 2, and `price > 1001` on line 6. Before line 6, `price` is only 500, 800, 1000 or 1600, so 1001 never occurs.

## Extra challenge

Skip tests that never reach the changed line, show that statuses stay the same, and count the runs saved.
