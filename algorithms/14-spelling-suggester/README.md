# 14. Spelling Suggester

Build a tool that suggests the right word when someone mistypes it. It helps writers fix slips such as two letters typed in the wrong order.

**Time:** about 6–10 hours

Before you start, you should know strings, two-dimensional tables and sorting with more than one rule.

## What to build

- Load a word list where each word has a use count. Ignore letter case.
- `check WORD`: if the word is empty or holds anything but the letters a to z, print `invalid word`. If it is listed, print `correct`.
- Otherwise print up to 3 words at distance 2 or less, or `no suggestions`.
- Distance is the fewest steps to change one word into the other. A step adds, removes or replaces one letter, or swaps two neighbour letters. A swapped pair may not be edited again.
- Order by distance, then higher count, then alphabet.
- Fill your own table for each distance. Do not make a table when the two lengths differ by more than 2. Report how many tables each check made.

## Sample word list

```text
the 500    then 90    than 80    them 70    hat 40
cat 60     cart 25    care 45    act 30     at 300
form 50    from 200   farm 35    fort 10    receive 20
recipe 15  abc 5      home 55    hole 55    house 65
```

## Build and check

1. Write the slow version: a recursive distance with no table. Add `distance A B`. `distance teh the` is 1, `distance teh then` is 2, `distance teh than` is 3, and `distance ca abc` is 3.
2. Build the table version. It must give the same number as the slow version for every pair of listed words. `check THE` is `correct`, `check c4t` is `invalid word`, and `check zzzzzz` is `no suggestions`.
3. Add ranking. `check teh` gives `the, then, them`. `check frm` gives `from, form, farm`. `check hoe` gives `hole, home, the`. `check recieve` gives only `receive, recipe`.
4. Add the length skip and the table count. `check ca` gives `cat, at, care` and makes 17 tables. `check recieve` makes 3 tables. A table for words of lengths m and n has at most (m + 1) × (n + 1) cells; check this bound with a cell counter.

## Hints

- What do the first row and first column of the table mean?
- For a swap, which earlier cell holds the answer from before both letters?

## Extra challenge

Make a replacement cost less when the two letters are neighbours on your keyboard, and show how the ranking changes.
