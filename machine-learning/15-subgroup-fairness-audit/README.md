# 15. Subgroup Fairness Audit

Build a report that compares an old and a new fault detector separately for each kind of equipment. It helps a made-up building manager see whether a "better" system is worse for some group.

**Time:** about 8–12 hours

Before you start, you should know the four outcomes of a yes-or-no prediction: TP (fault caught), FP (false alarm), TN (healthy passed), FN (fault missed).

## What to build

- Read counts per `system` and `group`. Reject negative or non-whole counts and repeated lines.
- Both systems judged the same items. Reject the input if a group's faulty total (`TP + FN`) or healthy total (`FP + TN`) differs between them.
- TPR (share of faults caught) is `TP / (TP + FN)`. FPR (share of healthy items wrongly flagged) is `FP / (FP + TN)`. A zero bottom number gives `undefined`.
- Show every rate with its bottom number. Mark it `small` if that number is below a chosen minimum, 10 by default.
- A gap is the largest minus the smallest group rate, ignoring small and undefined ones.
- Calculate overall rates by adding counts first, never by averaging rates.
- A group is `worse` if, with a large enough sample, the new TPR is more than 0.05 lower, or the new FPR more than 0.05 higher.
- Give each rate a Wilson 95% range, which shows how unsure it is. With rate `p`, count `n` and `z = 1.96`: `centre = (p + z²/2n) / (1 + z²/n)`, `half = z × √(p(1−p)/n + z²/4n²) / (1 + z²/n)`. The range is centre ± half.

## Sample data

Each cell is `TP, FP, TN, FN`.

| Group | Old system | New system |
| :--- | ---: | ---: |
| Pumps | 30, 10, 90, 10 | 36, 12, 88, 4 |
| Fans | 18, 6, 54, 12 | 24, 6, 54, 6 |
| Lifts | 8, 4, 36, 4 | 5, 4, 36, 7 |
| Valves | 0, 0, 7, 2 | 2, 0, 7, 0 |
| Doors | 0, 1, 4, 0 | 0, 0, 5, 0 |

## Build and check

1. Overall, old then new: TPR 0.667 and 0.798, FPR 0.099 and 0.104, accuracy (share correct) 0.834 and 0.868. The new system looks better.
2. Per group, Lifts TPR falls from 0.667 to 0.417 and is `worse`. No other group is. Valves rates are marked small. Doors TPR is undefined.
3. With minimum 10, the TPR gap is 0.150 for old and 0.483 for new. Minimum 12 gives the same. With 13, Lifts TPR becomes small, the gaps are 0.150 and 0.100, and no group is worse. State this in the report.
4. Wilson ranges for Lifts TPR: old 0.391 to 0.862, new 0.193 to 0.680. They overlap, so also print "evidence is limited". Valves new TPR is 1.000 on 2 faults, with range 0.342 to 1.000. Move one Fans item from TN to TP in the new system only: the input is rejected.

## Hints

- Keep counts as the source of truth and derive everything from them.
- Show the worst group next to the overall number.

## Extra challenge

Use resampling (drawing items again at random, with repeats) to estimate how often the new Lifts TPR beats the old one. Treat the two systems' results as separate samples and say why that is a simplification.
