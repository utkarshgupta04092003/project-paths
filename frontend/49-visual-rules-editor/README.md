# 49. Visual Rules Editor

Build an editor that helps a shop worker combine conditions and see which orders match, without writing code.

**Time:** about 20–26 hours

Before you start, you should know how to work with tree-shaped data (items that contain other items), use recursion, and build forms that change with a choice.

## What to build

- Let users add, edit, and delete rules and groups. A group matches All (AND) or Any (OR) of its contents. The top group is level 1; allow groups down to level 3.
- Region and Status support “is” and “is not”, ignoring case and outer spaces. Amount supports “above” and “at least”, comparing numbers.
- Let users move a rule to another group using a visible control.
- Mark a rule with a blank value, or a non-number amount, “Incomplete” and ignore it. Also ignore a group with nothing usable inside, and say so. It neither matches nor blocks rows.
- Update results at once. Show matching IDs in order and a count for each usable group on its own. With no usable rules, show all orders and “No conditions”. If none match, show “No rows match”.
- Save the rule tree across reloads. Support keyboard use and fit 360 pixels wide.

## Sample orders

| ID | Region | Amount | Status |
| :--- | ---: | ---: | ---: |
| 1 | North | 80 | Open |
| 2 | North | 150 | Open |
| 3 | South | 150 | Closed |
| 4 | North | 250 | Closed |
| 5 | South | 300 | Open |
| 6 | East | 100 | Open |
| 7 | North | 200 | Open |
| 8 | West | 220 | Closed |

## Build and check

1. Set the top group to Any. Inside it, add All group A: Amount above 100 and Status is Open. Expect IDs 2, 5, 7.
2. Add All group B under the top: Region is North and Amount above 200. B alone matches 4. Overall expect 2, 4, 5, 7.
3. Delete both rules in B: expect 2, 5, 7. Add an Amount above rule with no value, then enter `abc`. It stays Incomplete and the result stays. Enter 200. Expect 2, 4, 5, 7, 8.
4. Move B's rule into A. B is ignored and only 5 matches. Reload and check. Add a group inside A; it cannot contain another group. Change A's Status value to `Paused` for “No rows match”. Delete A and B to show all eight orders. Using only the keyboard at 360 pixels wide, add Region is not North: expect 3, 5, 6, 8.

## Hints

- Give every rule and group a lasting ID, so edits reach the right one.
- Let a group's result be true, false, or “ignore me”.
- Draw the editor and work out matches from the same tree.

## Extra challenge

Show, for a chosen order, which rules passed or failed and why it did or did not match.
