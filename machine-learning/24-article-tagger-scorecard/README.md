# 24. Article Tagger Scorecard

Build a tool that scores a tagger which may give an article several tags, or none. It helps a made-up news club choose how confident the tagger must be before it adds a tag.

**Time:** about 8–11 hours

Before you start, you should know sets, precision (share of predictions that are right), recall (share of true items found) and F1 (one score combining both).

## What to build

- Tags are `sport`, `money`, `health` and `tech`. The tagger gives each article a whole score from 0 to 9 for each tag. A tag is predicted when its score is at least that tag's threshold.
- Reject unknown tags, missing scores and repeated article IDs. A true tag listed twice counts once. No true tags is allowed.
- For each tag count TP (right predictions), FP (wrong predictions) and FN (missed tags). F1 is `2TP / (2TP + FP + FN)`.
- Micro F1 adds the counts of all tags, then computes one F1. Macro F1 averages the four tag F1 values. If a bottom number is zero, print `n/a` and leave that tag out of the average.
- Exact matches: articles whose predicted set equals the true set. Hamming loss: wrong tag decisions divided by all decisions.
- Tune each tag separately on the tuning set: try thresholds 1 to 10 and keep the highest F1. On a tie keep the larger threshold.
- Save the thresholds.

## Sample data

Scores are in the order sport, money, health, tech.

| Tuning article | True tags | Scores |
| :--- | ---: | ---: |
| A01 | sport | 9 1 0 2 |
| A02 | sport, tech | 8 2 1 7 |
| A03 | sport | 6 0 2 1 |
| A04 | sport, money | 4 7 0 0 |
| A05 | money | 1 9 1 3 |
| A06 | money | 0 5 6 2 |
| A07 | money, tech | 2 4 0 8 |
| A08 | money | 5 3 1 1 |
| A09 | health | 3 2 4 0 |
| A10 | health | 0 1 3 6 |
| A11 | tech | 2 6 2 5 |
| A12 | none | 1 2 5 3 |

| Test article | True tags | Scores |
| :--- | ---: | ---: |
| T1 | sport | 4 3 0 1 |
| T2 | money, tech | 1 4 2 5 |
| T3 | health | 0 2 2 0 |
| T4 | none | 4 1 3 4 |

## Build and check

Show F1 to three decimals.

1. Score the tuning set with every threshold at 5. Tag F1 values are 0.750, 0.667, 0.000 and 0.857. Micro F1 is 0.643, macro F1 0.568, exact matches 4 of 12, and Hamming loss is 10/48.
2. Tune. Thresholds are sport 4, money 3, health 3 and tech 5. Tech thresholds 4 and 5 tie.
3. Score the tuning set again: micro F1 0.848, macro F1 0.830, exact matches 7 of 12.
4. Restart, load the thresholds and score the test set. Micro F1 is 0.600 with 1 exact match. All thresholds at 5 give 0.400, also with 1 exact match. Explain why the test score is lower than 0.848. A tag `travel` is rejected.

## Hints

- Write one function that scores given thresholds, and reuse it while tuning.
- Exact matches punish one wrong tag as hard as four.
- Never look at test scores while tuning.

## Extra challenge

Tune one shared threshold instead, and compare both choices on both sets.
