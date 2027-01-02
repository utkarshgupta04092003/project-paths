# 20. Nearest Shop Finder

Build a tool that finds the closest open shop to a point on a town map. It helps people on foot find what they need without checking every shop.

**Time:** about 12–16 hours

Before you start, you should know trees, recursion and straight-line distance (Pythagoras).

## What to build

- Each shop has a unique name, whole x and y positions and a type. Two shops may share a position.
- `nearest X Y [TYPE] [N]` prints the N closest open shops (N is 1 if missing), or `none`.
- `within X Y R [TYPE]` prints all open shops at distance R or less. R below 0 is invalid.
- Order results by distance, then name.
- `add`, `remove`, `close` and `open` change shops. Closed shops are never shown. Adding a used name prints `name taken`.
- Build a k-d tree: a tree that splits shops by x at one level, by y at the next. At loading, split at the middle value so the tree is balanced; later additions need not rebalance. Search the side holding the query point first. Skip a branch only when it cannot hold a better or tied result. Count shops visited.

## Sample shops

| Name | x | y | Type |
| :--- | ---: | ---: | ---: |
| Apple | 2 | 3 | grocery |
| Bread | 5 | 4 | bakery |
| Corner | 9 | 6 | grocery |
| Daily | 4 | 7 | grocery |
| Elder | 8 | 1 | pharmacy |
| Fresh | 7 | 2 | grocery |
| Green | 2 | 8 | pharmacy |
| Honey | 6 | 6 | bakery |
| Ink | 0 | 0 | grocery |
| Juice | 10 | 10 | bakery |
| Kiosk | 5 | 4 | grocery |
| Loaf | 1 | 5 | bakery |
| Mint | 9 | 2 | pharmacy |
| Nest | 3 | 1 | grocery |

## Build and check

1. Write the slow version that scans every shop. `nearest 5 5` is Bread; with `grocery` it is Kiosk; with `pharmacy` it is Green. `nearest 5 5 3` gives `Bread, Kiosk, Honey`.
2. Add `within`. `within 5 5 3` gives `Bread, Kiosk, Honey, Daily`. `within 2 0 3` gives `Nest, Ink, Apple`.
3. Build the tree and compare it with the scan for every point from 0 to 10 in x and y. `nearest 9 4` and `nearest 8 4` are both Corner, after ties; `nearest 9 4 pharmacy` is Mint. Close Bread and Kiosk: `nearest 5 5` is Honey. Add `Oat 5 5 bakery`: it wins. Remove it and Honey returns. Close all three pharmacies: `nearest 5 5 pharmacy` is `none`.
4. Replace all shops with 10000 grocery shops, one at every x and y from 0 to 99, named `S`, two digits of x, two of y. `nearest 50 50` is `S5050` and visits at most 500 shops. `within 50 50 1` gives `S5050, S4950, S5049, S5051, S5150`. `within 0 0 2` finds 6 shops.

## Hints

- How far is the query point from the splitting line? What does that say about the far side?
- A removed shop can stay in the tree as a marker.

## Extra challenge

Rebuild the tree when more than half of its entries are removed, and show the visit counts before and after.
