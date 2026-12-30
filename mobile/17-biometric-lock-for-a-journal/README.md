# 17. Biometric Lock for a Journal

Gate a fictional journal using the platform's local authentication interface.

**Time:** about 11–16 hours

Before you start, you should know local storage and lifecycle callbacks.

## What to build

- Start locked.
- Accept platform success or a supported device credential fallback.
- Return to locked after 30 seconds backgrounded.
- Remove note previews from the app switcher as supported by the platform.

## Sample fixture

Use test entry Moon and a fake authentication adapter supporting success, cancel and unavailable states. The test clock reads elapsed background seconds.

## Build and check

1. Launch with no session and verify Moon is absent from the visible UI.
2. Cancel authentication, see locked state, then succeed and see Moon.
3. Background for 29 seconds and return unlocked; verify the app obscures its snapshot where supported.
4. Background again for 30 seconds and return locked; simulate unavailable and show the configured fallback or a device-setup action.

## Hints

- Use platform authentication and keep access decisions in one shared state.

## Extra challenge

Allow manual locking from any journal screen.
