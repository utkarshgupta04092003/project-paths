# 01. Price Calculator Test Suite

Write automated tests (code that checks other code) for a small shop's price calculator. Your tests help a shop owner charge customers the right amount.

**Time:** about 4–6 hours

Before you start, you should know how to write functions, loops and `if` statements, and how to run a program. No testing experience is needed.

## What to build

- A copy of the calculator below, in your language. All money is in whole cents.
- A test suite where each test states an input, the expected result and the actual result. It runs with one command and counts passes and failures.
- Each line has a price and a quantity. A price below 0 or a quantity below 1 gives `invalid line`.
- A line with quantity 10 or more gets 10% off that line. Then members get 5% off the sum. Round each discount down.
- Coupon `SAVE500` takes 500 off when the amount after those discounts is 3000 or more. An empty coupon means none. Any other text gives `unknown coupon`.
- Delivery costs 400 when the amount after all discounts is below 5000. It is free from 5000. An empty cart costs 0, whatever the coupon.

## Code under test

Type it exactly. It may not follow the rules. `//` divides and rounds down. `error` stops the function.

```text
function total(lines, member, coupon):
    if lines is empty: return 0
    amount = 0
    for each line in lines:
        if line.price < 0 or line.qty < 0: error "invalid line"
        lineTotal = line.price * line.qty
        if line.qty > 10:
            lineTotal = lineTotal - (lineTotal * 10 // 100)
        amount = amount + lineTotal
    if member:
        amount = amount - (amount * 5 // 100)
    if coupon == "SAVE500":
        if amount > 3000: amount = amount - 500
    else if coupon != "":
        error "unknown coupon"
    if amount <= 5000: amount = amount + 400
    return amount
```

## Sample tests

Lines are written as (price, quantity).

| Test | Lines | Member | Coupon | Expected |
| :--- | ---: | ---: | ---: | ---: |
| T1 | none | no | empty | 0 |
| T2 | (1200, 2) | no | empty | 2800 |
| T3 | (333, 3) | yes | empty | 1350 |
| T4 | (1000, 1) | no | FREE | `unknown coupon` |
| T5 | (450, 12), (999, 1) | yes | SAVE500 | 5067 |

## Build and check

1. Type the calculator and write T1–T5. All five pass.
2. A boundary is the value where a rule changes. Add 11 one-line, non-member tests: price 200 with quantities 0, 1, 9, 10 and 11; quantity 1 with prices 4999, 5000 and 5001 and no coupon; and quantity 1 with prices 2999, 3000 and 3001 with `SAVE500`. Work out each expected value from the rules before running. Exactly 4 of the 11 fail.
3. Fix one mistake at a time and rerun everything. Each fix removes exactly one failure. At the end all 16 tests pass.
4. Put each mistake back, one at a time, then restore the fix. Each time, exactly one test fails.

## Hints

- Read "or more" and "below" slowly. Then compare them with the symbols in the code.
- Do not copy an expected value from the program's output. Calculate it on paper.

## Check your findings

| Input (not a member) | Right | Wrong |
| :--- | ---: | ---: |
| (200, 0), no coupon | `invalid line` | 400 |
| (200, 10), no coupon | 2200 | 2400 |
| (3000, 1), `SAVE500` | 2900 | 3400 |
| (5000, 1), no coupon | 5000 | 5400 |

The mistakes, in row order: quantity 0 is accepted, the bulk discount starts at 11, the coupon needs more than 3000, and 5000 still pays delivery.

## Extra challenge

Put your test cases in a data table, so that adding a case needs one new row and no new test code.
