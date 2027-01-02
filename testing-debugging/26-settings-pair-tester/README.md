# 26. Settings Pair Tester

Build a tool that picks a small set of test setups covering every possible pair of settings. It helps a team that cannot test every combination.

**Time:** about 10–14 hours

Before you start, you should know nested loops, sets, recursion (or another way to try combinations) and basic counting.

## What to build

- Read settings with their values, and rules naming two values that cannot appear together. A setup picks one value for every setting.
- A pair is two values from different settings. It is required only if at least one allowed setup contains it.
- A checker takes a list of setups. It reports invalid setups with the broken rule and repeated setups. Invalid setups cover nothing.
- It reports covered and missing required pairs, and names impossible pairs separately.
- A generator finds a smallest set covering all required pairs. The same input must give the same output.
- A runner tries each chosen setup on an app and reports failures.

## Sample settings

| Setting | Values |
| :--- | ---: |
| browser | firefox, chrome, safari |
| os | windows, mac, linux |
| theme | light, dark |
| language | en, ar |

Rules: R1 safari with windows, R2 safari with linux, R3 mac with ar are not allowed.

Handmade list (browser, os, theme, language):

```text
H1 firefox windows light en
H2 chrome  mac     dark  en
H3 safari  mac     light en
H4 firefox linux   dark  ar
H5 chrome  windows light ar
H6 safari  windows dark  en
H7 firefox mac     light ar
H8 chrome  linux   light en
H9 firefox windows light en
```

## Build and check

1. List all combinations: 36, of which 22 are allowed. There are 37 pairs, and 33 are required. The impossible ones are safari–windows, safari–linux, mac–ar and safari–ar.
2. Check the list. H6 breaks R1, H7 breaks R3, H9 repeats H1. The list covers 30 pairs and misses firefox–mac, safari–dark and windows–dark. No setup can hold two of these, so it needs three more.
3. Generate. The smallest set has 8 setups. Your search must show that no set of 7 works.
4. Make a fake app that fails when `theme` is dark and `language` is ar. Your 8 setups must report at least one failure, and all 22 report exactly 4. Then change the fault to chrome with linux and dark: all 22 report 2. Record whether your 8 find it.

## Hints

- Decide whether a pair is possible by searching allowed setups, not by reading the rules alone.
- Try set sizes from small to large. Which pairs force a lower limit?

## Extra challenge

Let the user give setups that must be included, then add as few as possible.

## Check your findings

| Shortcut | Right | Wrong |
| :--- | ---: | ---: |
| Count invalid setups in the list | 3 missing | nothing missing |
| Require every written pair | 33 | 37 |
| Skip only pairs named by a rule | 33 | 34 |

Why 8? safari needs both themes, so two setups. firefox and chrome each need three operating systems, so three each. Pairwise testing covers pairs, not every fault that needs three values.
