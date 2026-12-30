# 19. Counterfactual Model Explanations

Explain why a fictional plant-maintenance model recommends a visit.

**Time:** about 12–17 hours

Before you start, you should know simple weighted scores.

## What to build

- Use score 2×dryness + heat, recommend when score≥10.
- Allow integer changes.
- Treat heat as immutable.
- Find the fewest permitted dryness steps to cross the boundary.

## Sample fixture

Fixtures A dryness 3 and heat 3, B dryness 4 and heat 2, C dryness 0 and heat 1. Dryness must stay in [0,4].

## Build and check

1. Score A=9, B=10, C=1.
2. For A suggest increasing dryness to 4, score 11.
3. For B suggest decreasing dryness to 3, score 8.
4. For C report no feasible increase because the maximum score is 9.

## Hints

- Distinguish a model explanation from a claim that an action causes an outcome.

## Extra challenge

Include two editable features with different change costs.
