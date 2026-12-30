# 13. API Boundary Test Suite

Test a local lending API you build as a fixture.

**Time:** about 8–12 hours

Before you start, you should know HTTP clients, JSON and assertions.

## What to build

- Define POST /loans accepting id and member.
- Return 201 on a new ID, 409 for a duplicate and 400 for a missing member.
- GET /loans returns stored IDs.
- Reset state between tests.

## Sample fixture

Inputs L1 for Ada, repeated L1 for Bo, and L2 with member omitted. Have a faulty fixture option which writes a record before validating its member.

## Build and check

1. Create L1 and verify status 201 and stored IDs [L1].
2. Submit the repeated L1 and verify 409 and Ada remains its member.
3. Submit invalid L2 and verify 400 and one stored loan.
4. Enable the faulty fixture and confirm the state assertion detects the added L2, then disable it and rerun.

## Hints

- Check observable state even when the status code is correct.

## Extra challenge

Test independent executions with a new fixture store each time.
