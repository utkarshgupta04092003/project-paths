# 02. Ten-Bug Shopping Cart

Find, report and fix ten planted bugs in a shopping cart. You practise the work that protects shoppers from wrong bills and shops from wrong stock counts.

**Time:** about 6–9 hours

Before you start, you should know how to use lists and lookup tables, handle errors, and write simple automated tests.

## What to build

Make a test suite, a bug report for each fault (steps, expected, actual) and a fixed cart. The cart must follow these rules. A rejected call changes nothing.

- `add(code, qty)`: an unknown code gives `unknown item`. A quantity below 1 gives `bad quantity`. Adding a code again increases its one line. A line above stock gives `not enough stock`.
- `setQty(code, qty)`: a code not in the cart gives `not in cart`. A negative quantity gives `bad quantity`. Above stock gives `not enough stock`. Zero removes the line. `remove(code)` removes a line, or gives `not in cart`.
- `count()` is the number of units. `subtotal()` is the sum of price × quantity.
- `discount()` is 10% of the subtotal, rounded down, when the subtotal is 2000 or more. Otherwise it is 0.
- `shipping()` is 0 for an empty cart. Otherwise it is 300, or 0 when subtotal minus discount is 3000 or more. `total()` is subtotal minus discount plus shipping.
- `checkout()` gives `empty cart` if there are no lines. It checks all lines against stock first. If all fit, it reduces stock, empties the cart and returns the total.

## Sample data and buggy code

Money is in cents. `//` divides and rounds down. `error` ends the call there; changes already made stay.

```text
price = {PEN:150, PAD:400, BAG:2500, INK:999}
stock = {PEN:20, PAD:5, BAG:2, INK:0}
lines = empty list of (code, qty)
find(code) returns that line, or none

function add(code, qty):
    if code not in price: error "unknown item"
    if qty < 0: error "bad quantity"
    if qty > stock[code]: error "not enough stock"
    if find(code) exists: find(code).qty = qty
    else: append (code, qty) to lines
function setQty(code, qty):
    if find(code) is none: error "not in cart"
    if qty < 0: error "bad quantity"
    if qty >= stock[code]: error "not enough stock"
    find(code).qty = qty
function remove(code): delete the line with this code, if any
function count(): return number of lines
function subtotal(): return sum of price[line.code] * line.qty
function discount():
    if subtotal() > 2000: return subtotal() * 10 // 100
    return 0
function shipping():
    if lines is empty or subtotal() >= 3000: return 0
    return 300
function total(): return subtotal() - discount() + shipping()
function checkout():
    if lines is empty: error "empty cart"
    amount = total()
    for each line in lines:
        if line.qty > stock[line.code]: error "not enough stock"
        stock[line.code] = stock[line.code] - line.qty
    empty lines
    return amount
```

Add two test helpers: `reset()` restores the starting stock and empties the cart, and `setStock(code, n)` imitates a sale elsewhere.

## Build and check

1. Type the code. After `reset()`, add 1 PAD and 1 BAG. Expect count 2 and total 2910. Checkout returns 2910 and leaves 4 PAD and 1 BAG.
2. Write tests for every rule, especially exact limits, zero, repeats and failed calls. Keep going until you have ten separate faults, with a report for each.
3. Fix one fault at a time. Its test must fail before the fix and pass after. Rerun all tests.
4. After `reset()`, add 2 PEN, 3 PEN and 5 PAD: count 10, total 2775. Set PAD to 0: count 5, total 1050. Checkout returns 1050, leaving 15 PEN, 5 PAD and count 0.

## Hints

- After a rejected call, inspect the cart and stock, not only the message.
- Try values just below, at and just above each limit.

## Check your findings

Each row starts after `reset()`.

| Calls | Right | Wrong |
| :--- | ---: | ---: |
| `add(PEN,0)` | `bad quantity` | accepted |
| `add(PEN,2)`, `add(PEN,3)`, `subtotal()` | 750 | 450 |
| `add(PAD,3)`, `add(PAD,3)` | second rejected | accepted |
| `add(PAD,1)`, `setQty(PAD,5)` | accepted | rejected |
| `add(PEN,1)`, `setQty(PEN,0)`, `checkout()` | `empty cart` | 300 |
| `remove(BAG)` | `not in cart` | silent |
| `add(PEN,3)`, `count()` | 3 | 1 |
| `add(PAD,5)`, `discount()` | 200 | 0 |
| `add(PEN,20)`, `total()` | 3000 | 2700 |
| `add(PEN,2)`, `add(BAG,2)`, `setStock(BAG,1)`, `checkout()`, read PEN stock | 20 | 18 |

## Extra challenge

Generate long sequences of calls from a fixed list, and after each call check that no quantity or stock is negative.
