# 16. Character Prediction Baseline

Train a small next-character model on original text tokens.

**Time:** about 11–16 hours

Before you start, you should know probability and frequency tables.

## What to build

- Count within-word adjacent pairs.
- Never cross word boundaries.
- Use one pseudocount per symbol in fixed vocabulary.
- Report probabilities and handle unseen contexts.

## Sample fixture

Train on aba and aca with vocabulary a,b,c. Test a→b, a→c, b→a and an unseen predecessor d.

## Build and check

1. Count a→b and a→c once each; b→a and c→a once each.
2. For a, report probabilities a=.2, b=.4, c=.4.
3. For b, report a=.5, b=.25, c=.25.
4. For d, report a uniform distribution; compare validation pair a→b against a uniform baseline.

## Hints

- Check every distribution sums to one within tolerance.

## Extra challenge

Compare a two-character context against this baseline on held-out text.
