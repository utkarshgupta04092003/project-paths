# 03. Price Band Lookup

Build a tool that finds the postage price for a parcel and answers questions about a sorted parcel log. It helps a small post desk, even when its lists grow very long.

**Time:** about 4–6 hours

Before you start, you should know functions, lists, loops and reading a file.

## What to build

- Use binary search: look at the middle of a sorted list, throw away the half that cannot hold the answer, and repeat. Write it yourself.
- `price W`: W is a whole number of grams. A band covers every weight above the previous limit, up to and including its own. Zero or less is `invalid`. Above the last limit is `too heavy`.
- Reject a band file whose limits do not strictly increase (each larger than the one before).
- `find W`: in the parcel log, print the first and last position (counting from 0) with weight W, and how many there are. If none, print `none` and the position where W could be inserted to keep the order.
- `between A B`: count parcels from A to B, both included. A above B is `bad range`.
- `report`: parcels and income per band, plus the `too heavy` count. Find each band's count by searching, not by visiting every parcel.

## Sample data

Bands:

| Limit (g) | Price (₹) | Limit (g) | Price (₹) |
| :--- | ---: | ---: | ---: |
| 20 | 18 | 750 | 95 |
| 50 | 25 | 1000 | 120 |
| 100 | 35 | 1500 | 160 |
| 200 | 45 | 2000 | 200 |
| 350 | 60 | 3000 | 280 |
| 500 | 75 | 5000 | 420 |

Read the left pair downward, then the right pair.

Parcel log, already sorted:

```text
15, 20, 20, 21, 50, 100, 100, 100, 100, 200,
350, 350, 351, 500, 750, 1000, 1000, 1500, 5000, 5001
```

## Build and check

1. Write a slow `price` that checks bands from the top. Then write the binary one and compare them for every W from -1 to 5001. Weights 1 and 20 cost 18, 21 costs 25, 350 costs 60, 351 costs 75, 1001 costs 160, and 5000 costs 420. Weight 5001 is `too heavy` and 0 is `invalid`.
2. Add `find` and `between`. `find 100` gives first 5, last 8, count 4. `find 20` gives 1, 2, 2. `find 15` gives 0, 0, 1. `find 99` is `none`, insert at 5. `between 21 350` is 9, `between 101 199` is 0, `between 5 1` is `bad range`.
3. Add `report`. Counts in band order are 3, 2, 4, 1, 2, 2, 1, 2, 1, 0, 0, 1, with 1 too heavy. Income is ₹1474.
4. Make a list of 1000000 values where the value at position i is `i ÷ 1000`, rounded down. `find 500` gives 500000, 500999, 1000. Count a probe each time a search reads a list value. The first-position and last-position searches may each use at most 20 probes. A scan from the start reads 500001 values just to reach the first match.

## Hints

- Finding "the first value at least W" can answer most of these commands.
- Decide whether your high end is inside or outside the search area, and never mix the two.

## Extra challenge

Answer `cheapest over P`: the lightest weight whose price is more than P rupees, assuming prices rise with weight.
