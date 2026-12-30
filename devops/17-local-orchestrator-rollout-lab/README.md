# 17. Local Orchestrator Rollout Lab

Deploy two replicas locally and observe how an orchestrator handles a rollout.

**Time:** about 12–17 hours

Before you start, you should know containers and use a local Kubernetes cluster or equivalent.

## What to build

- Set a memory request and limit.
- Declare readiness separately from process liveness.
- Make a good revision ready and a bad revision stay alive but unready.
- Roll back through the orchestrator.

## Sample fixture

Tiny service revisions A and B report A and B; C stays alive and fails readiness. Set desired ready count to 2, memory request 32 MiB and limit 64 MiB.

## Build and check

1. Deploy A and inspect two ready replicas and the configured resource values.
2. Roll out B and wait until both ready replicas are B.
3. Roll out C with one extra replica allowed and zero unavailable during update. Confirm C is never in ready endpoints and at least two B replicas serve.
4. Roll back to B and confirm exactly two ready B replicas after convergence.

## Hints

- Check endpoint eligibility separately from process status.

## Extra challenge

Compare readiness and startup probes when startup is slow.
