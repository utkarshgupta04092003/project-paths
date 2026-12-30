# 07. Rule-Based Test Generator

Build a tool that reads rules for a form and creates test cases from them. It saves testers from writing every limit and missing-value check by hand.

**Time:** about 14–18 hours

Before you start, you should know how to read structured text from a file, work with values of different types, and write tests.

## What to build

- Read a rule file with fields in order. A field has a unique name, a type (`integer`, `text` or `choice`) and `required`. Integers and text have `min` and `max` (for text, its length). Choices have a non-empty list.
- Reject duplicate names, unknown types, `min` above `max`, text `min` below 1 and empty choice lists with a clear message.
- The base case uses each integer's `min`, `a` repeated `min` times for text, and the first choice.
- Change one field at a time, in this order. Integer: min−1, min, max, max+1, missing, text `x`. Text: `a` repeated min−1, min, max and max+1 times, missing, number 5. Choice: each listed value, `other`, missing, empty text.
- Each case states which fields should be rejected. Missing is valid only for optional fields.
- Start with the base case. Skip inputs identical to earlier ones. Number cases from 1. The same rules must always give the same file.
- Run cases against a validator, a function that returns rejected field names in rule order. Report ID, input, expected and actual for failures.

## Sample rules and validator

| Field | Type | Required | Limits or choices |
| :--- | ---: | ---: | ---: |
| age | integer | yes | 8 to 99 |
| name | text | yes | length 2 to 20 |
| level | choice | yes | new, club, expert |
| seats | integer | no | 0 to 3 |

The validator receives a map. A missing field has no key. `integer` means a whole number value, not text.

```text
validate(in):
    bad = []
    if in has no age or age is not integer: add "age"
    else if age < 8 or age >= 99: add "age"
    if in has no name or name is not text: add "name"
    else if length(name) < 2 or length(name) > 21: add "name"
    if in has level and level != ""
       and level not in [new,club,expert]: add "level"
    if in has no seats: add "seats"
    else if seats is integer and (seats < 0 or seats > 3): add "seats"
    return bad
```

## Build and check

1. Parse the sample and generate cases: 21 in total, 7 valid and 14 invalid. Make one bad rule file for each rejection rule.
2. Run them against the validator: 15 pass and 6 fail. Add pair cases using each field's first invalid value from your list, for every two fields. All 6 pairs pass, each naming both fields.
3. Fix the validator. All 27 cases pass.
4. Generate from new rules: `crew` integer 1–4, `code` text 3–3, `boat` choice `[kayak]`, all required. Expect 13 cases, 2 valid and 11 invalid. No generator code may change.

## Hints

- Keep "which values to try" apart from "is this value allowed".
- Do not call the validator to decide what it should return.
- Missing, empty text and zero are three different inputs.

## Check your findings

Other fields hold their base values.

| Changed value | Expected rejected | Actual |
| :--- | ---: | ---: |
| age = 99 | none | age |
| name = 21 letters | name | none |
| level missing | level | none |
| level = empty text | level | none |
| seats missing | none | seats |
| seats = `x` | seats | none |

These six cases come from five bugs: the top age is rejected, names of 21 are accepted, `level` is not required, optional `seats` is required, and text in `seats` is not checked.

## Extra challenge

Save a failing input, simplify its other optional fields, and report the smallest input that still fails.
