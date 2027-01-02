# 29. Market Stall Days

Build a game about running a food stall: buy stock, set prices and pay rent. Players, and you as the designer, learn how one price changes the whole week.

**Time:** about 11–16 hours

Before you start, you should know lists, functions and simple tables.

## What to build

- Start with 20 coins. A bun costs 2 to buy and a jam jar 5. Each morning choose how many of each to buy and both selling prices (whole coins). Refuse an order you cannot pay.
- Customers arrive in a fixed order and buy at most one item. `b4` buys a bun priced 4 or less. `j7` buys jam priced 7 or less. `b3/j7` tries the bun first, then jam.
- A **miss** is a customer who leaves empty-handed although a wanted item was priced low enough but sold out. After a day with any miss, the last customer of the next day does not come.
- Buns last two days; older ones sell first. At evening, unsold second-day buns are thrown away. Jam never spoils.
- Then pay 3 coins rent. Below 0 coins the game is lost. Surviving all days wins.
- Show a daily report: sales, misses, thrown buns and coins. Save after each day.
- A **balance table** reruns the same orders at other bun prices.

## Sample days and plan

| Day | Customers | Buy buns | Buy jam | Bun price | Jam price |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 1 | b4 b3 b5 j7 b3 | 5 | 2 | 3 | 7 |
| 2 | b3 b4 j8 b3/j7 b5 | 2 | 0 | 3 | 7 |
| 3 | b5 b3 b3 j7 | 4 | 1 | 4 | 7 |
| 4 | b4 b4 j6 b5 b3/j8 | 2 | 0 | 5 | 6 |

## Build and check

1. Ordering 6 buns and 2 jam on day 1 is refused. With the table's order, coins after rent are 16, with 1 bun and 1 jam left.
2. Day 2 ends with 25 coins and one miss (`b5`), so the day 3 `j7` does not come. Day 3 ends with 13 coins, 3 buns and 1 jam.
3. Day 4 ends with 17 coins, one miss, 2 buns thrown and 2 kept. Load a seven-day game with no customers and order nothing: you have 2 coins after day 6 and lose on day 7.
4. Run the balance table with one bun price for all four days. Price 3 ends with 26 coins and no buns thrown. Price 4 ends with 19 coins and 3 thrown. Price 5 has 3 coins on day 4, so that order is refused; mark the row "failed".

## Hints

- Keep a day's rules in one function that receives stock and coins and returns new values.
- Store fresh and second-day buns separately.

## Extra challenge

Change rent or a cost so that a different price wins, and explain why with your table.
