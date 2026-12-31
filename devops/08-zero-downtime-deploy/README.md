# 08. Zero-Downtime Deploy

Build a deploy command that replaces a running app with a new version while users keep getting answers. It helps a team release without closing the service.

**Time:** about 15–22 hours

Before you start, you should know how to run several processes, configure or write a router (a server that forwards requests), and check an app's health.

## What to build

- Users call one router address. `deploy <version>` starts a new copy beside the live one.
- It waits up to 30 seconds for `GET /ready` to return 200. It then runs a smoke test (a quick check): three calls to `/work?ms=0` on the new copy, each returning 200 with the new version.
- Only then does all new traffic move to it. The old copy drains (finishes requests it already has) for up to 10 seconds, then stops.
- If readiness or the smoke test fails, stop the new copy, keep the old one, and exit with a failure code.
- A second deploy during a deploy is refused. Deploying the live version prints `already live` and changes nothing.
- `rollback` safely deploys the version that was live before the current one, with its saved options. Failed deploys never count.
- The live version survives a router restart.

## Sample app and versions

`GET /version` and `GET /work?ms=N` return `{"version": n}`; `/work` waits N milliseconds first. `/ready` returns 503 until the app is ready.

| Version | Options |
| :--- | :--- |
| 1, 3, 7 | ready at once |
| 2 | ready after 5 seconds |
| 4 | never ready |
| 5 | ready, but `/work` returns 500 |
| 6 | ready after 10 seconds |

Write a load script: 10 workers repeatedly call `/work?ms=200`, recording status and version. A lost connection is a failure.

## Build and check

1. Start version 1. Run load for 20 seconds: no failures, all version 1.
2. Run load for 60 seconds and deploy 2 after 10 seconds. No failures. Version 2 does not appear during its 5 second warm-up. Every request started after the deploy command ends gets 2.
3. Send `/work?ms=8000`. One second later, deploy 3. The long request returns 200 with version 2. New requests then get 3.
4. Start the load again and keep it running. Deploy 4: it fails after about 30 seconds. Deploy 5: the smoke test fails. During both, there are no load failures, and only 3 answers. Roll back: the version becomes 2. Start deploy 6, then deploy 7 at once: 7 is refused and 6 goes live. Deploy 6 again: `already live`. Stop the load and restart only the router: `/version` returns 6.

## Hints

- Switching where new requests go is different from stopping the old process.
- What must be written down before the router can restart safely?
- Test each failure while the load script runs.

## Extra challenge

Send one request in ten to the new version for a trial period before switching fully.
