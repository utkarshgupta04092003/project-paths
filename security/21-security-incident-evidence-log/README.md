# 21. Security Incident Evidence Log

Correlate fictional alerts into a minimal incident record for an on-call team.

**Time:** about 14–19 hours

Before you start, you should know timestamp sorting and structured logs.

## What to build

- Group events by request ID.
- Allow only declared event fields in exports.
- Record source and timestamps for audit.
- Assign severity using fixed evidence rules.
- Do not modify source files.

## Sample fixture

Events: 09:00,R1,auth_failed; 09:01,R1,access_denied; 09:02,R2,config_changed; 09:03,R2,review_approved. Severity high for an unapproved config change and medium for same-request auth_failed plus access_denied; the remaining cases are informational.

## Build and check

1. With events through 09:02, R1 is medium and R2 is high.
2. Add 09:03 and recalculate: R1 stays medium, R2 is informational.
3. Export both timelines sorted and confirm no raw personal fields appear.
4. Run the import twice and confirm each source event appears once, using a stable source and row identifier.

## Hints

- Keep recorded evidence separate from analyst decisions.

## Extra challenge

Test handling a late review event carrying an earlier timestamp.
