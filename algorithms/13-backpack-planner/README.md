# 13. Backpack Planner

Build a tool that chooses what to pack when a bag has a weight limit. It helps a hiker get the most useful load, and shows why the obvious method can fail.

**Time:** about 8–12 hours

Before you start, you should know lists, nested loops and recursion (a function that calls itself).

## What to build

- Read items with a number, name, whole weight in kg (0 or more) and whole value (0 or more). Reject other input.
- `pack C` prints the best set of items with total weight at most C, with its value and weight. Each item is used once at most.
- Best means highest value, then lowest weight, then fewest items. If still equal, compare the two sorted lists of item numbers from the start; the smaller number wins.
- `take NAME` forces an item in and `ban NAME` keeps it out, until `reset`. If the forced items are too heavy, or one item is both, print `impossible`.
- `greedy C` takes items by value per kg, highest first (equal: lower number first; weight 0 comes before all others), adding each one that still fits. It ignores items of value 0.
- Solve `pack` with dynamic programming (build answers for small limits and reuse them). Count table cells filled: at most items × (C + 1).

## Sample items

| Item | Number | Weight | Value |
| :--- | ---: | ---: | ---: |
| tent | 1 | 9 | 50 |
| stove | 2 | 5 | 27 |
| food | 3 | 5 | 26 |
| water | 4 | 5 | 26 |
| rope | 5 | 2 | 8 |
| lamp | 6 | 2 | 5 |
| torch | 7 | 2 | 5 |
| camera | 8 | 4 | 15 |
| chair | 9 | 7 | 14 |
| book | 10 | 3 | 5 |
| canoe | 11 | 20 | 200 |
| sticker | 12 | 0 | 0 |

## Build and check

1. Write the slow version: try all 4096 sets. `pack 15` gives stove, food, water: value 79, weight 15. `pack 14` gives tent, stove: 77. `pack 0` gives no items, value 0.
2. Add `greedy`. `greedy 15` is 77 and `greedy 10` is 50, but `pack 10` is stove, food: 53. `greedy 13` is 63, but `pack 13` is tent, camera: 65. At limit 11 both give tent, rope: 58.
3. Build the table. It must match the slow version for every limit from 0 to 40. With `ban camera`, `pack 13` is tent, rope, lamp: 63. After `reset` and `take camera`, `pack 15` is tent, rope, camera: 73, and `pack 3` is `impossible`.
4. Replace the items with 100 items, numbered 1 to 100, each of weight 2 and value 3. `pack 101` gives items 1 to 50, value 150, weight 100, using at most 10200 cells. The slow version cannot finish this.

## Hints

- For one item and one limit, there are only two choices. What does each one leave?
- A cell that stores only the value cannot settle ties or name the items.

## Extra challenge

Allow up to a given number of copies of each item.
