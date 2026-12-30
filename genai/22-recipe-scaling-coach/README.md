# 22. Recipe Scaling Coach

Build a coach that changes a recipe for a different number of people and explains the change in plain English. It helps home cooks avoid mistakes in kitchen sums.

**Time:** about 6–9 hours

Before you start, you should know how to let a language model request a tool (a function your code runs), check named fields, and round numbers. Any local or hosted model is fine.

## What to build

- Take one recipe and one message at a time. Ask for `action` (`scale`, `ask`, or `not_in_recipe`) and `servings` (number or null). The number must appear in the latest message. Learners type numbers as digits.
- For `scale`, your calculation tool returns the factor and each new amount. It accepts only whole servings from 1 to 40. Otherwise, show the problem and no amounts.
- Always scale from the original recipe, not from the last result. Round grams to the nearest whole gram, with halves going up. Round eggs up, and show both the exact and rounded count. Leave "a pinch" unchanged.
- Then ask the model for an `explanation` of at most 60 words. Every number written with digits in it must come from the recipe, the request, or the tool result.
- If a reply fails a check, retry once. For a failed first reply, show an error. For a failed explanation, show the tool's amounts without it.

## Sample recipe

Oat snack bites, for 4 people. There is no baking time on this card.

| Ingredient | Amount |
| :--- | ---: |
| Oats | 200 g |
| Raisins | 100 g |
| Honey | 60 g |
| Eggs | 2 |
| Salt | a pinch |

## Build and check

1. Send "Make it for 6 people." Check for 300 g oats, 150 g raisins, 90 g honey, 3 eggs, and a pinch of salt.
2. Send "Now for 2." Check for 100 g, 50 g, 30 g, and 1 egg. Then send "Now for 3." Check for 150 g, 75 g, 45 g, and 2 eggs, marked as rounded up from 1.5.
3. Send "Make it for 0 people." and then "Make enough for the whole club." Check that neither shows new amounts and that the second asks how many people. Send "How long should I bake it?" Expect `not_in_recipe` and no made-up time.
4. Feed your validator a made-up reply with `servings: 8` for the message in step 1. Then feed it the explanation "Use 320 g oats" for the same request. Check that both are rejected.

## Hints

- Keep each amount and its unit in separate fields.
- The model reads the request and explains. Your code does every sum.

## Extra challenge

Add cups or spoons using a small conversion table that you supply for each ingredient. Refuse any conversion the table does not cover.
