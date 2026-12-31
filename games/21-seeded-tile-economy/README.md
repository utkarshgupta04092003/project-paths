# 21. Seeded Tile Economy

Build a strategy game about running a small solar farm on a random map, with computer players to compare against. Players learn when more building stops paying.

**Time:** about 15–21 hours

Before you start, you should know two-dimensional lists, functions and reproducible random numbers (the same start gives the same results).

## What to build

- The map is 4 wide and 3 high. Cells are numbered 0–11, row by row. The player enters a seed (starting number).
- For each cell, set `s = (s × 29 + 17) mod 128`. Then `s ÷ 32`, rounded down, picks: 0 rock, 1 shade, 2 open, 3 sunny. Yields are: shade 1, open 3, sunny 5.
- Start with 10 coins. A game lasts 6 days. Each day, click to build one item or press Space to skip; then collect income.
- A **panel** costs 6. It earns its cell's yield, +2 per neighbouring mirror, -1 per neighbouring panel, never below 0. A **mirror** costs 4 and earns nothing itself. Neighbours are up, down, left and right. P and M choose the item.
- Reject rock, used cells and unaffordable items.
- At least 55 coins after day 6 wins; otherwise you lose. R restarts the same seed; N asks for another.
- Add three computer players on identical maps, building at most one affordable item a day:
  - **Linear:** a panel on the lowest empty buildable cell.
  - **Greedy:** a panel on the highest yield; ties use the lowest number.
  - **Smart:** the panel or mirror that raises today's total income most. Skip if none raises it. Ties use the cheaper item, then the lower number.
- Test mode takes a seed and a list of builds.

## Sample maps

Seed 7 (`#` rock, digits are yields):

```text
3 5 1 1
# 5 3 5
5 1 # #
```

## Build and check

1. Generate seed 7 and match the map. Seed 135 gives the same map. Seed 1 begins shade, open, rock, shade. Building on cell 4 is rejected.
2. Play a panel on cell 1: day 1 ends with 9 coins. On day 2, try cell 1 again: rejected, still day 2 with 9 coins. Run Linear: it builds on 0, 1, 2, 3, skips day 5, then builds on 5. It loses with 12 coins.
3. Run Greedy: cells 1, 5, 7, 8, 0, 6. Daily income is 5, 8, 13, 18, 19, 18. It wins with exactly 55.
4. Run Smart: panels on 1, 7, 8, 5, then mirrors on 6 and 9. It wins with 74. Now run all three on seeds 0–127 and show wins and average coins. Running twice gives identical tables. Restart restores 10 coins, day 1 and an empty map.

## Hints

- Write one function that returns total income for any layout. Smart can try each build on a copy.
- Give each policy its own copy of the map.

## Extra challenge

Change one price or the winning target, and use your tables to explain how the balance shifts.
