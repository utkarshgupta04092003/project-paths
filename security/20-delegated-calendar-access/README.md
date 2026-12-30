# 20. Delegated Calendar Access

Let a local demo client read a fictional calendar with delegated permission.

**Time:** about 14–19 hours

Before you start, you should know APIs and use a standard identity provider and client library.

## What to build

- Use test users and a local provider.
- Request read scope only.
- Enforce scope at the resource.
- Reflect grant revocation and expiry through supported provider mechanisms.
- Keep failure messages generic.

## Sample fixture

User Ari owns one event named Open studio. Use authorization code flow with library defaults and configure a fake or controllable expiry. No external identity account is required.

## Build and check

1. Approve read access and see Open studio from the demo client.
2. Use the authorized client against the app's write route and see a denied response plus unchanged calendar.
3. Revoke the grant and check further read attempts are denied after the configured provider propagation window.
4. Grant read again, advance beyond expiry without renewing, and verify the resource denies access.

## Hints

- Document which identity provider setting makes revocation observable to the resource.

## Extra challenge

Show separate calendars with independently granted access.
