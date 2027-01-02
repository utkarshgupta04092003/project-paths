# 28. Word Meaning Map

Build a tool that finds words used in similar ways, by counting their neighbours. It helps a made-up reading club explore how words relate in a small story book.

**Time:** about 8–11 hours

Before you start, you should know nested maps, square roots and sorting with tie rules.

## What to build

- Each line is one sentence. Make it lowercase, remove punctuation and split it at spaces. Remove `the` and `a`.
- Then remove words that appear fewer than 2 times in the whole text.
- A word's context vector counts every word within `window` places before or after it, in the same sentence.
- Offer a direction mode, where "drinks before me" and "drinks after me" are counted separately.
- Cosine similarity is the dot product (multiply matching counts and add) divided by both vector lengths. A length is the square root of the sum of squared counts. An all-zero vector gives `n/a`.
- For a word, list its nearest words, highest similarity first. Values within 0.000000001 are tied; list ties alphabetically. Leave out the word itself. Reject unknown words.
- Show one word's counts, so a person can see why two words match.

## Sample text

```text
The cat drinks milk.
The dog drinks water.
A cat drinks water.
The dog drinks milk.
The cat chases a mouse.
The dog chases a ball.
The dog chases the mouse.
The fox chases the mouse.
The fox chases the ball.
The boy drinks milk.
The boy drives a van.
The girl drives the bus.
A girl drives a van.
The owl sleeps.
Stop!
Stop!
```

## Build and check

Use window 1 without direction unless stated. Show three decimals.

1. The tool keeps 14 words and drops `bus`, `owl` and `sleeps`. All counts together total 50. `cat` has drinks 2 and chases 1.
2. The nearest three to `cat` are `dog` 0.949, `milk` 0.894 and `water` 0.894. For `dog` they are `cat` 0.949, `ball` 0.707 and `fox` 0.707. `drinks` with `chases` is 0.273. `stop` is `n/a`.
3. Turn on direction mode. The nearest three to `cat` become `dog` 0.949, `boy` 0.632 and `fox` 0.447, and `milk` is now 0.000. Explain what changed.
4. With window 2 and no direction, `cat` with `dog` is 0.919. Save the counts, restart and get the same values. A query for `bus` is rejected.

## Hints

- Remove words before measuring distances, and notice that this moves words closer.
- Store only counts above zero.
- Test one sentence by hand before using all of them.

## Extra challenge

Replace raw counts with positive pointwise mutual information (a score for neighbours that meet more often than chance). Compare the neighbour lists.
