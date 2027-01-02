# 29. Cricket Points Table

Build the league table for a short cricket season, including the rules that separate teams level on points. It helps organisers publish a table nobody can argue with.

**Time:** about 10–14 hours

Before you start, you should know grouped queries, `CASE` (if-then inside a query) and window functions (calculations over groups of rows). You need not know cricket.

## What to build

- Each row is a match between two teams. More runs wins. Equal runs is a tie. Status `no result` means the match was not finished.
- A win gives 2 points, a tie or no result 1, a loss 0.
- `overs` counts batting time: 6 balls make an over, so `18.3` is 18 overs and 3 balls (111 balls). Reject a row with a ball part above 5.
- **Net run rate** is runs scored per over faced, minus runs conceded per over bowled, across all matches. A team that is `allout` counts as facing 20 overs. Leave out no-result matches. Show 3 decimals.
- Rank by points, then wins. For teams still level, count points only from matches among those teams (**head to head**). Then use net run rate, then name.
- If one step separates some of a level group, the rest go to the next step. Do not start again.

## Sample data

File: [matches.csv](matches.csv), 12 rows.

## Build and check

1. Load. Expect 11 matches and M12 rejected. M9 has Cubs facing 111 balls.
2. Give one row per team per match (22 rows). Totals for runs scored and overs faced: Ants 540 and 80; Bulls 612 and 72.
3. Build the table:

| Team | Played | Won | Lost | Tied | No result | Points | Net run rate |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ants | 4 | 3 | 1 | 0 | 0 | 6 | -0.077 |
| Bulls | 4 | 3 | 1 | 0 | 0 | 6 | 2.000 |
| Drakes | 5 | 1 | 2 | 1 | 1 | 4 | -0.575 |
| Cubs | 4 | 1 | 2 | 1 | 0 | 3 | -0.738 |
| Eels | 5 | 1 | 3 | 0 | 1 | 3 | -0.547 |

   Ants and Cubs rank higher through head to head, despite lower run rates.

4. Edit the file: in M3 give Drakes 131 runs, in M8 give Drakes 139, and delete M11. The order becomes Bulls, Ants, Drakes, Cubs, Eels. Ants, Cubs and Drakes have 4 points and beat each other in a circle, so run rate decides: -0.223, -0.450 (Drakes) and -0.724 (Cubs).

## Hints

- Turn overs into balls when loading, and work in balls.
- Add up all runs and balls before dividing. Do not average match rates.
- A head-to-head result depends on who is in the group, so compute the group first.

## Extra challenge

Explain each neighbouring pair in the final table with one line, such as "level on points and wins; ahead on head to head".
