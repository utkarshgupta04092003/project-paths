# 06. Flaky Test Repair

Repair a flaky test suite (tests that pass or fail without any code change). You make the hidden causes controllable, so a team can trust a red result again.

**Time:** about 12–16 hours

Before you start, you should know unit tests, shared variables, test setup, and how to loop over combinations of settings.

## What to build

- The app and seven tests below, using a `world` object in place of the real clock, delays and random picks.
- A runner that runs the suite with any settings, records each result and keeps going after failures. Each run starts with fresh app data and a new `world` with `tick = 0`.
- A report naming the one setting that decides each failing test, and any other test involved.
- Repaired tests that still check the product rules. Do not delete tests, rerun until green, or accept every answer.
- Product rules: a new basket is empty. Before 12:00 the greeting is "Good morning", otherwise "Good afternoon". Tags appear once each, in no promised order. An export is ready within 30 ticks. The winner is chosen by `pick`. Every order ID is different.

## Sample code and tests

`world.now` is in seconds since midnight. `mod` is the remainder, `//` rounds down, and list positions start at 0.

```text
basket = []
orders = []
readyAt = none
addItem(x): append x to basket
greeting():
    if world.now mod 86400 < 43200: return "Good morning"
    return "Good afternoon"
listTags():
    tags = ["bread","jam","tea"]
    if world.reverseTags: return tags reversed
    return tags
startExport(): readyAt = world.tick + world.delay
advance(n): world.tick = world.tick + n
exportReady(): return world.tick >= readyAt
pickWinner(names): return names[world.pick mod length(names)]
placeOrder():
    id = world.now // 60
    append id to orders
    return id

A: expect length(basket) == 0
B: addItem("apple"); expect length(basket) == 1
C: expect greeting() == "Good morning"
D: expect listTags() == ["bread","jam","tea"]
E: startExport(); advance(10); expect exportReady()
F: expect pickWinner(["Ira","Jo","Kim"]) == "Ira"
G: a = placeOrder(); world.now = world.now + world.gap
   b = placeOrder(); expect a != b
```

| Setting | First value | Second value |
| :--- | ---: | ---: |
| Test order | A to G | G to A |
| `now` at run start | 32400 | 46800 |
| `reverseTags` | false | true |
| `delay` | 5 | 15 |
| `pick` | 0 | 1 |
| `gap` | 61 | 1 |

## Build and check

1. Run once with all first values. All seven tests pass.
2. Run all 64 combinations. Only 1 run is fully green. Of 448 test results, 256 pass and 192 fail. Six tests fail 32 times each; one never fails.
3. Change one setting at a time from the first run to find each cause. Decide whether the test or the app is wrong. Write the reason using a product rule.
4. Repair and run all 64 again: 448 passes. Add an afternoon greeting test. Check that two orders also differ with `gap = 0`. Then break each rule on purpose and confirm that a test fails.

## Hints

- The test that fails is not always the test that caused the problem.
- A test should set what it depends on, and allow what the rules allow.
- One cause is not a testing problem.

## Check your findings

| Changed from the first run | Expected by test | Actual |
| :--- | ---: | ---: |
| Order G to A | A: basket size 0 | 1 |
| `now = 46800` | C: morning | afternoon |
| `reverseTags = true` | D: bread, jam, tea | tea, jam, bread |
| `delay = 15` | E: ready | not ready |
| `pick = 1` | F: Ira | Jo |
| `gap = 1` | G: different IDs | both 540 |

Causes: B leaves data behind; C and F depend on settings they never set; D demands an order; E waits a fixed time. G has found a real app bug: IDs made from the current minute repeat.

Repairs include a fresh basket per test, comparing sorted tags, advancing until ready with a limit of 30, and numbering orders with a counter.

## Extra challenge

Make the runner try test orders from a written list and print the shortest order that still causes a failure.
