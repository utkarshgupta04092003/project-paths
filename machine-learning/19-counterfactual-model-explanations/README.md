# 19. Counterfactual Model Explanations

Build a tool that explains why a model recommends a plant-care visit and what the owner could change to avoid it. It helps a made-up houseplant club act on advice.

**Time:** about 9–13 hours

Before you start, you should know weighted sums, nested loops and sorting with tie rules.

A counterfactual is the smallest realistic change that would have given a different answer.

## What to build

- Each plant has whole numbers: `dryness` 0–4, `pests` 0–3, `yellow` (leaves) 0–5, `heat` 0–3. Reject anything else.
- `score = 3×dryness + 4×pests + 2×yellow + 2×heat`. Recommend a visit when score ≥ 20.
- Show each feature's points, largest first; ties follow the order above.
- The owner can only lower values: water (dryness, cost 1 per step), spray (pests, cost 3), trim (yellow, cost 2). Heat cannot be changed.
- The owner may lock any action, for example no spray near pets.
- For a recommended visit, try every allowed combination and return one that brings the score below 20. Choose lowest total cost, then fewest steps, then lowest new score.
- If none exists, say so and give the lowest reachable score.
- If no visit is recommended, show how many points below 20 the plant is.
- Say clearly that this explains the model, not what will truly keep the plant healthy.

## Sample data

| Plant | Dryness | Pests | Yellow | Heat | Locked |
| :--- | ---: | ---: | ---: | ---: | ---: |
| A | 4 | 1 | 2 | 1 | none |
| B | 1 | 3 | 2 | 1 | none |
| C | 0 | 3 | 4 | 2 | none |
| D | 2 | 2 | 3 | 0 | none |
| E | 1 | 1 | 1 | 2 | none |
| G | 1 | 2 | 3 | 3 | none |
| H | 0 | 3 | 1 | 3 | spray, trim |

## Build and check

1. Scores for A, B, C, D, E, G, H are 22, 21, 24, 20, 13, 23, 20. Only E needs no visit; it is 7 points below.
2. A, B and D: water one step (cost 1), giving 19, 18 and 17. C: spray one and trim one (cost 5), giving 18.
3. G: spray one (cost 3, score 19). Watering once and trimming once also costs 3 but takes two steps. H has no solution; its lowest score is 20. C with spray locked: trim three (cost 6, score 18).
4. Check all 480 possible plants with nothing locked: 254 need a visit, and each gets a suggestion that scores below 20, never raises a value and never changes heat. A plant with dryness 5 is rejected.

## Hints

- Generate candidate changes first, then filter, then sort.
- Keep the model and the explainer separate, so the explainer only asks for scores.
- Checking every option is fast here; no clever search is needed.

## Extra challenge

Show up to three different options that do not contain a smaller working option, and let the owner pick.
