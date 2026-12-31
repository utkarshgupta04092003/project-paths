# 02. Flower Type Classifier

Build a program that names a flower's type from two petal measurements. It helps volunteers at a made-up garden label their plants.

**Time:** about 6–9 hours

Before you start, you should know how to use lists, sort by a number, and count matching items.

## What to build

- Use k-nearest neighbours: find the `k` training flowers closest to the new one, and let them vote.
- Measure closeness as squared distance: `(length difference)² + (width difference)²`. At equal distance, the flower listed earlier in the training data comes first.
- If types tie on votes, choose the tied type whose neighbour is closest.
- Show the predicted type, the neighbours' IDs and their squared distances.
- Reject a missing, non-number or non-positive measurement. `k` must be a whole number from 1 to the number of training flowers.
- Choose `k` from 1, 3 and 5 by leave-one-out: predict each training flower from all the others and count correct answers. On a tie, take the largest `k`. Never use test flowers to choose.
- Compare with a baseline that always predicts the most common training type.

## Sample data

Measurements are in millimetres. Keep this order.

| Training ID and type | Length | Width |
| :--- | ---: | ---: |
| B1 Bluecup | 10 | 2 |
| B2 Bluecup | 12 | 3 |
| B3 Bluecup | 11 | 4 |
| S1 Sunstar | 30 | 10 |
| S2 Sunstar | 32 | 12 |
| S3 Sunstar | 31 | 9 |
| S4 Sunstar | 14 | 5 |
| R1 Redbell | 20 | 20 |
| R2 Redbell | 22 | 22 |
| R3 Redbell | 19 | 23 |

| Test ID and true type | Length | Width |
| :--- | ---: | ---: |
| T1 Bluecup | 11 | 3 |
| T2 Sunstar | 31 | 11 |
| T3 Redbell | 21 | 21 |
| T4 Bluecup | 14 | 4 |
| T5 Sunstar | 29 | 11 |
| T6 Redbell | 18 | 20 |

## Build and check

1. Load the data and predict T1 with `k = 3`. Expect Bluecup, with neighbours B2 (1), B3 (1), B1 (2), in that order.
2. Run leave-one-out. Expect 9/10 for `k = 1`, 9/10 for `k = 3`, and 5/10 for `k = 5`. Your program chooses 3.
3. Score the test set with `k = 3`: expect 6/6. The baseline (Sunstar) scores 2/6.
4. Predict T4 with `k = 1`: expect Sunstar, from S4 at distance 1. With `k = 3`, expect Bluecup from S4, B2 and B3. Predict T1 with `k = 0` and with `k = 11`: both are errors.

## Hints

- Write one function that accepts the training list. Leave-one-out can then pass it a shorter list.
- You do not need square roots to compare distances.
- Look at S4 on a chart and compare it with its neighbours.

## Extra challenge

Draw a map that colours every point of a grid by its predicted type, once for each `k`.
