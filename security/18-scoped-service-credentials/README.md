# 18. Scoped Service Credentials

Manage short-lived credentials for a fictional report service.

**Time:** about 11–15 hours

Before you start, you should know API authentication and time-based tests.

## What to build

- Let credentials carry separate read and write permissions.
- Use framework credential generation and store only verifier material.
- Expire at the stated minute.
- Provide a five-minute overlap for authorized rotation.

## Sample fixture

At minute 0 issue R with read only and W with read/write. R expires at 60; rotate R at minute 20, issue R2 with the same scope and expiry 80. Time units are minutes.

## Build and check

1. Check R can read and gets denied for writes. W can do both.
2. During minute 24, both R and R2 can read.
3. At minute 25, R is invalid and R2 still reads.
4. At minute 80, R2 is expired. W still has its originally configured expiry of 120.

## Hints

- Store non-secret credential identifiers separately for audit and revocation.

## Extra challenge

Add a dashboard showing active scopes, expiry and last use.
