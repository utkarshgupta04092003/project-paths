# 19. Reliable Datagram Simulator

Deliver application messages in order through a simulated lossy channel.

**Time:** about 16–22 hours

Before you start, you should know queues and timeouts.

## What to build

- Use stop-and-wait with sequence IDs and acknowledgments.
- Retry after three ticks.
- Suppress duplicate delivery and send an acknowledgment for a duplicate.
- Accept only the outstanding sequence's acknowledgment.

## Sample fixture

Payloads A then B. Drop the first A packet sent at tick 0, deliver retries immediately. Drop first B acknowledgment; timers advance under test control.

## Build and check

1. At tick 0 confirm receiver has nothing and sender is waiting for sequence 1.
2. At tick 3 retry A, accept it and acknowledge, then send and accept B while dropping B's first acknowledgment.
3. At tick 6 resend B, acknowledge it without redelivery and finish.
4. Inject duplicate acknowledgment for sequence 1 while waiting for B in a separate run and keep B outstanding.

## Hints

- Keep receive and send state independent.

## Extra challenge

Add a sliding window in the same in-memory fixture.
