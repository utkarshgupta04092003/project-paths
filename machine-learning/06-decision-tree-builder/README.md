# 06. Decision Tree Builder

Build a tool that learns yes-or-no questions from examples and uses them to predict whether a seedling will survive. It helps a made-up plant nursery explain its advice.

**Time:** about 14–19 hours

Before you start, you should know recursion (a function that calls itself), tree structures, and how to count labels.

## What to build

- Each row has `water` (times per week), `light` (hours per day) and `lives` (Y or N). Reject missing or invalid values.
- Each question is `column ≤ threshold`. Yes goes left. Thresholds are halfway between neighbouring distinct values in the current group.
- Measure mixture with Gini: `1 − (share of Y)² − (share of N)²`. Choose the question with the lowest average of the two children's Gini, weighted by row count.
- Ties go to `water` before `light`, then to the smaller threshold.
- Make a leaf (final answer) when a group is pure, the depth limit is reached, or no question lowers Gini. A leaf predicts the commoner label; a tie predicts N.
- Depth is the number of questions on a path. Make the limit configurable.
- Print the tree, explain each prediction by its path, and save and reload the tree.

## Sample data

Each entry is `ID(water, light) label`.

Training: P1(1,2) N, P2(3,1) N, P3(5,3) N, P4(7,2) N, P5(2,5) Y, P6(3,7) Y, P7(4,6) Y, P8(5,8) Y, P9(7,6) N, P10(8,7) N.

Noisy row for step 3: P11(4,9) N.

Test, never used for training: T1(2,2) N, T2(3,6) Y, T3(8,8) N, T4(5,9) Y, T5(4,10) Y, T6(6,3) N.

## Build and check

1. Train on P1–P10 with limit 2. The root (first question) is `light ≤ 4`, with weighted Gini 0.267. Its left side is a leaf N. Its right side asks `water ≤ 6`: yes gives Y, no gives N. Training score is 10/10.
2. Score the test rows: 6/6. A baseline that always predicts the commoner training label (N) scores 3/6. Save, restart, and explain T2: light above 4, water at most 6, answer Y.
3. Add P11. With limit 2 the questions stay the same (root Gini 0.312), training score is 10/11, and test is 6/6.
4. Raise the limit to 3. A new question, `light ≤ 8.5`, appears under the yes side of `water ≤ 6`. Training rises to 11/11, but test falls to 4/6 because T4 and T5 become N. This is overfitting: learning noise.

## Hints

- Write and test the Gini function before building the tree.
- Return a node from each recursive call.
- Compare unrounded scores; round only for display.

## Extra challenge

Prune the depth-3 tree using a separate validation set (data for tuning) that you design. Do not use the test rows.
