# 15. Copied Text Finder

Build a tool that finds passages shared by two documents. It helps a teacher or editor see exactly which words were reused, and where.

**Time:** about 8–12 hours

Before you start, you should know strings, remainders (the `mod` operation) and maps (key to value lookup).

## What to build

- Turn each file into words: delete apostrophes, lowercase everything, then split at anything that is not a letter or digit. Number words from 1.
- `compare A B K` finds equal runs of at least K words (K is 1 or more) that cannot be made longer on either side. Print start in A, start in B and length, ordered by A start, then B start.
- A run used twice in one file is reported each time.
- Print how many words of each file lie inside any reported run.
- A file with fewer than K words gives no runs.
- Use a rolling hash: a number for K words, updated by removing the oldest word and adding the next, without reading the other words. Confirm every hash match by comparing the words.

## Sample documents

File A:

```text
The river rose quickly after the long rain. Farmers moved their goats to higher ground. By Monday the bridge was closed, and children stayed home from school.
```

File B:

```text
FARMERS moved their goats to higher ground!
Nobody slept. The river rose quickly, people said.
Children stayed home from school, and the river rose quickly after the long rain. The bridge was open.
```

## Build and check

1. Split the files: A has 27 words and B has 33. Write the slow version, which compares every window (K words in a row) of A with every window of B. With K = 4 that is 24 × 30 = 720 comparisons.
2. Join window matches into runs. With K = 4 the output is (A, B, length): `1 10 4`, `1 22 8`, `9 1 7`, `23 16 5`. Covered words: 20 of 27 in A, 24 of 33 in B.
3. With K = 5, `1 10 4` disappears. With K = 3, the four runs stay and `18 30 3` is added, so B has 27 covered words. An empty file gives no runs.
4. Replace the inner search with your rolling hash. It must match the slow version for every K from 1 to 10. At K = 4, count 60 words added into hashes and 52 removed, over both files. Then set the hash remainder to 1, so all hashes are equal: the runs stay the same and you count 708 false matches (equal hashes, different words).

## Hints

- Give each different word a number, then treat a window like digits of one large number.
- A window match may be the middle of a long run. How do you avoid reporting it again?

## Extra challenge

Compare one document against ten, hashing the one document only once.
