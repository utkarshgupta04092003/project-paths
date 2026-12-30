# 17. Random Forest Vote Lab

Combine shallow trees and inspect how the ensemble changes a class vote.

**Time:** about 12–17 hours

Before you start, you should know decision trees and basic sampling.

## What to build

- Use seeded bootstrap samples.
- Train at least three trees with restricted per-split features.
- Aggregate by majority with ties choosing class 0.
- Report per-tree outputs alongside final votes.

## Sample fixture

Vote fixture for rows A,B,C across trees T1–T4: A=0,1,1,1; B=1,0,1,0; C=0,0,0,1. Use a synthetic training grid of x,y in 0..3 with label 1 when x+y≥4.

## Build and check

1. Aggregate the four fixed votes to A=1, B=0, C=0.
2. Remove T4 and check the votes become 1,1,0.
3. Train your ensemble on the grid twice with the same seed and confirm the sampled training IDs and outputs match.
4. Switch one seed and show at least one bootstrap sample changed. Keep accuracy as a measured result for your held-out split.

## Hints

- Test vote logic before training.

## Extra challenge

Report out-of-bag predictions for rows seen by fewer than all trees.
