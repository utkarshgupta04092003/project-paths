# 51. Publication Workflow With History

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Track drafts, sign-offs, scheduled releases, and rollback.

## Sample setup

Use a draft bulletin and roles for author, reviewer, and publisher. Choose a fixed release time.

## Build and check

1. Submit a draft and record reviewer approval for that exact revision.
2. Schedule it for release, advance the test clock, and check the public view shows it once.
3. Roll back to the last public version and keep both versions in history.

## Hints

- Keep the release time, approval, and content version linked.

## Extra challenge

Let the publisher schedule an entire issue with several approved articles.
