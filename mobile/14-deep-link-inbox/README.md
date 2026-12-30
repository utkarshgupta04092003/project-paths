# 14. Deep-Link Inbox

Open an exact message from a link in a fictional inbox.

**Time:** about 9–13 hours

Before you start, you should know routing and app lifecycle.

## What to build

- Recognize only declared inbox paths.
- Queue a valid pending route during sign-in.
- Consume it once after login.
- Handle unknown message IDs with an in-app state.

## Sample fixture

Inbox has IDs 12 and 18. Routes /messages/12 and /messages/18 are valid; /messages/99 maps to missing. Record route navigations with a local test adapter.

## Build and check

1. Cold-start signed out at /messages/12 and see sign-in, then message 12 once.
2. While the app is open, send /messages/18 and see message 18 without duplicate back-stack entries.
3. Send /messages/99: see missing message and a way back to the inbox.
4. Send an unrelated route: the current screen stays in place.

## Hints

- Resolve authentication before committing a pending route to the navigation stack.

## Extra challenge

Support an optional highlight token specific to your message schema.
