# 23. Label Agreement Checker

Build a tool that checks whether people who label the same data agree with each other. It helps a made-up help desk decide if its labels are good enough to train a model.

**Time:** about 6–9 hours

Before you start, you should know how to count in groups, work with proportions and read rows of text.

## What to build

- Read rows of `item,labeller,label`. Labels are `billing`, `bug` or `other`. Skip a blank label. Reject an unknown label, naming the line. A later row for the same item and labeller replaces the earlier one.
- Compare two labellers on only the items both labelled. Observed agreement `po` is the share with equal labels.
- Chance agreement `pe`: for each label, multiply the two labellers' shares of that label, then add the results. Use only the shared items.
- Cohen's kappa (agreement beyond chance) is `(po − pe) / (1 − pe)`. Print `n/a` if `pe` is 1 or no items are shared.
- List every disagreement, and count them by pair of labels, ignoring who chose which.
- Suggest a final label: one that has more than half of the labels given for the item. Otherwise print `review`.

Show ratios to three decimals.

## Sample data

B is billing, G is bug, O is other and `-` is blank. Write these out as rows.

```text
item 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20
Ana  B  B  B  B  B  B  B  B  G  G  G  G  G  G  O  O  O  O  O  O
Ben  B  B  B  B  B  B  G  O  G  G  G  G  B  O  O  O  O  O  -  -
Cho  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B  B
```

A second batch, kept in its own file, also has 20 items. Ana and Ben both say `other` on items 1–18. On item 19 Ana says `billing` and Ben `other`. On item 20 Ana says `other` and Ben `billing`.

## Build and check

1. Compare Ana and Ben. They share 18 items and agree on 14, so `po` is 0.778, `pe` is 0.340 and kappa is 0.664. Disagreements are billing–bug 2, billing–other 1 and bug–other 1.
2. Compare Cho with Ana, then with Ben. Ana–Cho has `po` 0.400 and kappa 0.000. Ben–Cho has `po` 0.389 and kappa 0.000. Explain what Cho's labels are worth.
3. Suggest final labels for the first batch: 9 billing, 4 bug, 4 other and 3 `review` (items 14, 19 and 20). On the second batch, `po` is 0.900 but kappa is −0.053. Explain how both can be true.
4. Add the row `14,Ben,bug` after the first batch. Ana–Ben kappa becomes 0.745. A row with label `bugg` is rejected. A fourth labeller Dee who says `billing` on all 20 items gives `n/a` against Cho.

## Hints

- Build a table of label against label first. Every number can come from it.
- A kappa below zero means agreement is worse than chance predicts.
- Keep the loaded labels apart from the calculations.

## Extra challenge

Support any number of labellers with Fleiss' kappa (a version of kappa for many people). State how you treat blanks.
