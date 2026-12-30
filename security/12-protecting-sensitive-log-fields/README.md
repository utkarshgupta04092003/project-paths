# 12. Protecting Sensitive Log Fields

Build a logger for an internal form that keeps sensitive fixture values out of its output.

**Time:** about 7–10 hours

Before you start, you should know maps and JSON.

## What to build

- Allow only event name, result, pseudonymous request ID and duration.
- Omit arbitrary nested details.
- Render records as one JSON object per line.
- Return a generic fallback on malformed input.

## Sample fixture

Events: (submit,ok,R1,8,contact=sample@example.test),(submit,invalid,R2,11,details.note=sample private note), and a malformed third record.

## Build and check

1. Render the first event with exactly four allowed fields.
2. Render the second and search the output: neither fixture sensitive value appears.
3. Log the malformed event as result log_input_invalid with no supplied fields.
4. Submit a valid request ID with a leading newline: reject it using a letters/digits/hyphens rule and emit exactly one fallback line.

## Hints

- Build fresh output records from allowlisted fields.

## Extra challenge

Add a test that probes new event fields for accidental logging.
