# 16. Account Recovery Workflow

Build a local test workflow for resetting a fictional account password through a fake mail sink.

**Time:** about 10–14 hours

Before you start, you should know sessions and time-controlled tests.

## What to build

- Use a library or framework for recovery tokens and password storage.
- Return the same generic response for known and unknown addresses.
- Expire links after 15 minutes.
- Consume each link once and revoke existing sessions on success.

## Sample fixture

Accounts Ari and Bo each have one session. Use a fake clock at 09:00 and synthetic inbox addresses under example.test. At 09:05 request a second link while exercising the fixture.

## Build and check

1. At 09:00 request recovery for Ari and an unknown account: responses match and the mail sink has only Ari's message.
2. At 09:04 redeem Ari's link: password changes, Ari's session ends and Bo stays signed in.
3. Redeem the used link again: it is rejected and the password stays unchanged.
4. Issue the second link at 09:05 and try at 09:20: it has expired and changes nothing.

## Hints

- Keep expiration and one-time consumption in the same trusted state update.

## Extra challenge

Add throttling for repeated recovery requests with a fake clock.
