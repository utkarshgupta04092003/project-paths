# 02. Word Counter with Its Own Hash Map

Build a tool that counts the words in a text, using a hash map you write yourself. A hash map finds a key quickly by turning it into a list position. Writers can use the tool to spot repeated words.

**Time:** about 6–9 hours

Before you start, you should know functions, lists, reading files and the remainder (`mod`) operation.

## What to build

- A word is an unbroken run of the letters a to z, after changing capitals to small letters. Everything else separates words.
- The map is a list of buckets (small lists of word and count pairs). A word's bucket is `hash mod capacity`, where capacity is the number of buckets. Do not use your language's map or set.
- The first hash is the sum of letter values: a=1, b=2, up to z=26.
- Words sharing a bucket form a chain. Search it from the front, and add new words at the end.
- Capacity starts at 8. If adding a new word leaves more than 3/4 × capacity words, double the capacity. Move old buckets from first to last, each chain front to back.
- Commands: `top N` (highest count first, ties alphabetical), `get WORD` (count or `not found`, plus the number of stored words compared) and `remove WORD` (`not found` if absent). Removing never shrinks the map.

## Sample text

```text
Tea? No tea. Eat at ten, net a hat!
No, ate at ten. The ant ate the net.
Tan ant, tan hat... TEA on, no?
```

## Build and check

1. Split and count with a simple list of pairs, searched front to back. Keep it as your slow version. There are 25 words, 13 of them different. `top 5` is `no 3, tea 3, ant 2, at 2, ate 2`.
2. Build the map with capacity fixed at 8. Bucket 2 holds `tea, eat, ate`, and bucket 5 holds `no, at, hat, on`. `get on` is 1 after 4 comparisons.
3. Add resizing and `remove`. Capacity becomes 16 when `a` is added and 32 when `on` is added. `get on` now takes 3 comparisons. `get tae` is `not found` after 3, and `get zoo` is `not found` after 0. Then `remove eat`: `get ate` is 2 after 2 comparisons. A second `remove eat` is `not found`. There are 12 words and capacity stays 32.
4. Generate all 1000 three-letter words using only a to j (`aaa` to `jjj`) and add each once. Capacity is 2048, but only 28 buckets are used and the longest chain has 75 words. Now change the hash: start at 0, and for each letter do `hash = hash × 31 + letter value`. No chain may exceed 10 words. Looking up all 1000 words must take at most 10000 comparisons. The slow list takes 500500.

## Hints

- During a resize, every word's bucket must be worked out again.
- Print the bucket lengths. What do `tea` and `eat` have in common?

## Extra challenge

Replace chains with open addressing: on a collision, try the next free position. Make removal still work.
