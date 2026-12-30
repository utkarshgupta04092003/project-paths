# 16. Characterization Test Harness

Build a safety net before cleaning up an old pricing rule.

**Time:** about 10–14 hours

Before you start, you should know parameterized tests and fees.

## What to build

- Represent current output as an executable fixture.
- Document each case before changing structure.
- Characterize a known quirk separately.
- Compare the old and rewritten functions on the same inputs.

## Sample fixture

Legacy behavior: base price 1000 cents; ages below 12 get 500; age 12 currently gets 500 despite the intended rule; age above 12 gets 1000. Test ages 3,11,12,13,70.

## Build and check

1. Capture output in order 500,500,500,1000,1000.
2. Run tests against a structurally rewritten equivalent and preserve all five values.
3. Change the intended threshold to exclude age 12: exactly the age-12 characterization test reports a difference.
4. Record an explicit approval marker in your fixture before adjusting age 12 expected output to 1000.

## Hints

- Separate structure edits from user-visible changes in your exercise history.

## Extra challenge

Add a property for ages strictly above the boundary.
