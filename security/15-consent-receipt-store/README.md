# 15. Consent Receipt Store

Store consent decisions for two independent data uses.

**Time:** about 9–13 hours

Before you start, you should know timestamps and event histories.

## What to build

- Represent each purpose separately.
- Keep a receipt for each decision and policy version.
- Only allow on an active grant to the current version.
- Break equal timestamps by event sequence.

## Sample fixture

Events (sequence,person,purpose,decision,version): 1,A,updates,grant,v1; 2,A,analytics,grant,v1; 3,A,updates,revoke,v1; 4,B,updates,grant,v1. Begin with policy v1 active.

## Build and check

1. After event 2, A has both permissions.
2. After event 4, A has analytics only, B has updates only, and there are four receipts.
3. Switch active policy to v2: neither person has any permission.
4. Append event 5 A,updates,grant,v2: A now has updates only and A's earlier receipts are available.

## Hints

- Compute effective state independently from the audit view.

## Extra challenge

Export a plain-language summary from the receipts.
