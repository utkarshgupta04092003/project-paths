# 16. Character Prediction Baseline

Build a tiny model that guesses the next letter of a word in a made-up language, and can invent new words. It helps a game designer create place names, and shows the basic idea behind text prediction.

**Time:** about 9–13 hours

Before you start, you should know frequency tables, probability and logarithms.

## What to build

- Words use only `a`, `b`, `c`. Reject other words and empty ones.
- Add a start mark `^` and end mark `$` to each word. Count each neighbouring pair, such as `^a` or `b$`. Pairs never cross words.
- The model predicts one of four symbols: `a`, `b`, `c`, `$`.
- Smoothing gives unseen pairs a small chance: `P(next after previous) = (pair count + k) / (all pairs with that previous + 4k)`. A context never seen gives 0.25 each.
- Score words by the average of `−ln(P)` over every predicted symbol, including `$`. Perplexity is `e` to that average: roughly how many equal choices the model is unsure between. Any zero probability gives `infinite`.
- Choose `k` from 1 and 0.1 using validation (checking) words only.
- Complete a word greedily: always add the likeliest symbol (ties go in the order a, b, c, `$`) until `$` or a length limit.
- Also generate words at random by these probabilities, from a seed (a number that fixes the random sequence), with a length limit.
- Save the counts.

## Sample data

Training words: `aba abac cab ab ca aba bac cac ab acab ba cab`

Validation words: `aba cac bb`

## Build and check

1. Train. The start mark is followed by a 6 times, b 2, c 4. After a: b 8, c 4, `$` 4. After b: a 5, `$` 5. After c: a 5, `$` 3.
2. With `k = 1`, after a: a 0.050, b 0.450, c 0.250, `$` 0.250. After b: a 0.429, b 0.071, c 0.071, `$` 0.429. After d: 0.250 each.
3. Score validation. With `k = 1`: average 1.215, perplexity 3.37. With `k = 0.1`: 1.330 and 3.78. Choose 1. A uniform baseline (all symbols equal) has perplexity 4.00. With `k = 0`, the result is infinite because `bb` never appeared.
4. With `k = 1` and a limit of 8 letters, greedy completion from `^` gives `abababab`. Save, restart, and check the same probabilities. `abd` is rejected. Then generate 10,000 words: the same seed gives the same list, every word uses only a, b, c, and 0.42 to 0.46 of them start with a. Empty words count in the total.

## Hints

- Check that each row of probabilities adds to 1.
- Add logarithms instead of multiplying many small numbers.
- Print the greedy path one symbol at a time.

## Extra challenge

Use the previous two symbols as context. Compare on new words and explain why longer context needs more data.
