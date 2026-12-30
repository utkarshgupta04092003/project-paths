# 17. Random Forest Vote Lab

Build a random forest (many small decision trees that vote) and show how each tree voted. It helps a made-up orchard team see why a group of weak rules can beat any one of them.

**Time:** about 11–15 hours

Before you start, you should know how a decision tree picks a question using Gini, a measure of how mixed the labels are: `1 − (share of 1)² − (share of 0)²`.

## What to build

- Each row has `x`, `y` and a label 0 or 1.
- Each tree asks one question, `feature ≤ threshold`. Thresholds are halfway between neighbouring distinct values in that tree's sample. Pick the lowest average Gini of the two sides, weighted by row count; ties take the smaller threshold.
- Each side predicts its commoner label; a tie predicts 0.
- A bootstrap sample draws as many rows as the data has, with repeats allowed. Out-of-bag rows are those a tree never drew.
- The forest takes the majority vote; a tie predicts 0. Show each tree's vote.
- Out-of-bag score: predict each training row using only trees that did not draw it. Skip rows with no such tree.
- Support two modes: samples typed in by hand, and samples drawn from a seed (a number that fixes random choices), with a random feature per tree.

## Sample data

Rows are `ID(x, y) label`: R1(0,0) 0, R2(1,1) 0, R3(3,0) 0, R4(0,3) 0, R5(2,2) 1, R6(3,2) 1, R7(2,3) 1, R8(3,3) 1.

| Tree | Feature | Sample rows drawn |
| :--- | ---: | ---: |
| T1 | x | R1 R2 R2 R3 R5 R5 R6 R8 |
| T2 | y | R1 R2 R3 R4 R5 R7 R7 R8 |
| T3 | x | R1 R3 R3 R4 R4 R6 R7 R8 |
| T4 | y | R1 R2 R3 R4 R4 R5 R6 R6 |

Test points: Q1(2,0), Q2(0,2), Q3(1.2,3), Q4(1.5,1.5), Q5(4,4).

Large data: all whole-number points with x and y from 0 to 9, label 1 when `x + y ≥ 10`. Points with `x + 2y` divisible by 5 are the test set (20 points). The other 80 train.

## Build and check

1. Train on the hand samples. The questions are T1 `x ≤ 1.5`, T2 `y ≤ 1.5`, T3 `x ≤ 1`, T4 `y ≤ 1.5`. In all four, "yes" predicts 0 and "no" predicts 1.
2. Each tree alone scores 7/8 on training; the forest scores 8/8. Q1 to Q5 give 0, 0, 1, 0, 1. Q1 and Q2 are 2–2 ties.
3. Out-of-bag: 6 rows get a vote (not R1 or R3), and all 6 are right. Remove T4: the training score drops to 7/8 because R3 becomes 1.
4. On the large data use 101 trees. The same seed gives identical samples, questions and votes; another seed changes at least one sample. The forest must score above the 11/20 of always predicting 0. The average out-of-bag share per tree should be between 0.33 and 0.40.

## Hints

- Test voting with typed-in predictions before training anything.
- Store each tree's drawn row IDs.

## Extra challenge

Allow two questions deep and compare test scores across tree counts 1, 11 and 101.
