# 10. Word Autocomplete

Build a tool that suggests popular words as someone types the first letters. It helps a user type faster in a small search box or note editor.

**Time:** about 8–12 hours

Before you start, you should know functions, maps, recursion and trees.

## What to build

- Write a trie: a tree where each step down is one letter, so words with the same start share a path. Do not use a trie library.
- Each word has a count of 1 or more. `add WORD N` creates it with count N, or adds N to it. `pick WORD` adds 1, or prints `not found`. `delete WORD` removes it, or prints `not found`.
- Change input to small letters. Anything but a to z, an empty word, or N below 1 is `invalid`.
- `suggest PREFIX` prints up to 3 words starting with it, highest count first, ties alphabetical. The prefix itself counts if it is a word. An empty prefix searches everything. No match prints `none`.
- After a delete, remove nodes (letter positions) that no longer lead to any word.
- `nodes` prints the node count, not counting the empty root.

## Sample words

```text
car 50     carpet 20   care 50
cart 30    cat 40      catalog 10
dog 60     dot 30      door 30
do 5       apple 25    app 25
ant 1      zoo 15
```

## Build and check

1. Add the words; `nodes` is 29. `suggest ca` gives `car, care, cat`; `car` gives `car, care, cart`; `do` gives `dog, door, dot`; the empty prefix gives `dog, car, care`; `app` gives `app, apple`; `x` gives `none`.
2. `add cat 15`, then `ca` gives `cat, car, care`. `pick dot`, then `do` gives `dog, dot, door`. `add Cab 50`, then `ca` gives `cat, cab, car`. `add ca7 1` is `invalid`. `nodes` is 30.
3. `delete car`: nodes stay 30, and `car` gives `care, cart, carpet`. Then delete `carpet`, `catalog`, `do` and `apple`: nodes become 27, 23, 23, 21. `delete ca` is `not found`. `ca` gives `cat, cab, care`.
4. Store each node's best 3, and keep them correct after changes. In a fresh trie, add all 10000 four-letter words using a to j, each with count 1. `nodes` is 11110. `suggest ab` gives `abaa, abab, abac`, following only 2 letter links. A plain list would check 10000 words. After `add abac 5`, `ab` gives `abac, abaa, abab`, and the empty prefix gives `abac, aaaa, aaab`. This change may recalculate only 5 stored lists.

## Hints

- A word may end at a node that has children.
- A node's best 3 can be built from its own word and its children's best 3. Which nodes can a change affect?

## Extra challenge

If a prefix has no match, suggest words for the longest part of it that does.
