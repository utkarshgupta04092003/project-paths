# 30. Fair Group Sample

Build a tool that picks a set number of people from each group for a survey, and can show later why each one was picked. It helps a club ask a few members without playing favourites.

**Time:** about 7–10 hours

Before you start, you should know window functions (such as numbering rows inside each group) and the remainder operator `mod`.

## What to build

- Load people, the plan (a quota, or wanted number, per group) and recently surveyed emails. Compare emails ignoring case.
- Exclude a person for the first reason that fits: `no group`, `no consent` (anything but `yes`), `recent`, `repeat` (the same email as a remaining row with a smaller ID).
- A run takes a **seed** (a starting number) from 1 to 100. Each person's ticket is `(id × seed) mod 101`. IDs must be 1 to 100.
- In each group, take the lowest tickets up to the quota. Input row order must not matter.
- Show every planned group, even with nobody eligible, with its **shortfall** (quota minus number taken).
- Show each chosen person's ticket and the group's **weight**: eligible (including anyone who declined) divided by chosen, 2 decimals. It says how many people one answer stands for.
- If a chosen person declines, take the next unused ticket in that group.
- Save the seed with the result.

## Sample data

Files: [people.csv](people.csv), [plan.csv](plan.csv), [recent.csv](recent.csv).

## Build and check

1. Apply the exclusions to 21 people. Six are excluded: 6, 18 and 19 `no consent`; 11 `recent`; 17 `repeat`; 20 `no group`. Fifteen are eligible.
2. Sample with seed 37. Person 11 would have ticket 3; person 21 has ticket 70.

| Group | Chosen IDs (ticket) | Eligible | Shortfall | Weight |
| :--- | ---: | ---: | ---: | ---: |
| junior | 3 (10), 1 (37), 4 (47) | 7 | 0 | 2.33 |
| senior | 9 (30), 12 (40) | 5 | 0 | 2.50 |
| staff | 14 (13), 15 (50), 16 (87) | 3 | 1 | 1.00 |
| alumni | none | 0 | 2 | none |

3. Shuffle the file and run again: same result. Then person 1 declines: person 7 (ticket 57) replaces them. Person 14 declines: nobody is left, so the staff shortfall becomes 2 and the weight 1.50.
4. Start again with no declines. Add `22,p22@club.test,junior,yes`: with ticket 6 they enter and person 4 drops out. Junior now has 8 eligible and weight 2.67; other groups do not change. Remove that row and use seed 2: junior becomes 1, 2, 3 and senior 8, 9. Explain why 2 is a poor seed for this formula.

## Hints

- Filter first, number second.
- Do not use your database's random function; you cannot rebuild its picks elsewhere.
- Decide how declines are stored, so that a rerun gives the same replacements.

## Extra challenge

Replace the formula with a hash (a fingerprint function) of seed and email, and test that all members get picked about equally often over many seeds.
