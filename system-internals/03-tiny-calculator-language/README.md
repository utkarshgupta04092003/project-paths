# 03. Tiny Calculator Language

Build an interpreter (a program that runs code) for a small calculator language with named values. It helps learners see how text becomes actions.

**Time:** about 10–14 hours

Before you start, you should know how to use recursion (a function calling itself), store values in a map, and represent a tree.

## What to build

- Each line is blank, `let name = expression`, or `print expression`. Names are a letter followed by letters or digits. `let` and `print` are not names.
- Expressions use whole numbers (digits only), names, `+ - * /`, a leading minus, and brackets. Leading minus binds tightest, then `* /`, then `+ -`. Equal levels group from the left.
- Division drops the fraction, moving toward zero.
- Every number and result must stay between -1000000000 and 1000000000.
- Parse (check the structure of) the whole line first, then evaluate left to right. On failure print `error line N: KIND`, change nothing, and continue. Kinds are `syntax`, `unknown_name`, `divide_by_zero`, and `overflow`.
- A tree mode prints each expression like `(+ 2 (* 3 4))`, with leading minus as `neg`.
- Do not use your language's `eval` or a parser generator.

## Sample program

```text
print 2 + 3 * 4
print (2 + 3) * 4
print 20 - 5 - 3
print 100 / 5 / 2
print -7 / 2
let x = 6
let y = x * x - 1
print y
print -x * -(y - 40)
let x = x + 1
print x
print z
print 5 / (x - 7)
print (2 + 3
let y = 1000000 * 1000001
print y
```

## Build and check

1. Split lines into tokens (numbers, names, symbols). `let y=x*x-1` and `let y = x * x - 1` give the same eight tokens.
2. Build trees. Line 1 is `(+ 2 (* 3 4))`, line 3 is `(- (- 20 5) 3)`, and line 9 is `(* (neg x) (neg (- y 40)))`.
3. Run the sample. Expect, in order: `14`, `20`, `12`, `10`, `-3`, `35`, `-30`, `7`, `error line 12: unknown_name`, `error line 13: divide_by_zero`, `error line 14: syntax`, `error line 15: overflow`, `35`.
4. Test edges, each as a one-line program. `print 2 3` and `print 4 $ 1` give `syntax`. `print - - 3` gives `3`. A script-made line `print ` + `1+` 1000 times + `1` gives `1001`. The number 1 inside 100 pairs of brackets gives `1`.

## Hints

- Try one function for each precedence level.
- Check the limit after every operation. A product of two legal numbers needs more than 32 bits.

## Extra challenge

Add `while expression` and `end`, running the block while the value is not zero. Add a step limit so endless loops stop.
