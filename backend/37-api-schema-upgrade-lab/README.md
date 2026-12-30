# 37. API Schema Upgrade Lab

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Keep old clients working while introducing a new record format.

## Sample setup

Use old client records with a Name field. Add a newer format with display name and optional nickname.

## Build and check

1. Serve the same saved person to the old and new clients in their expected formats.
2. Update the nickname with the new client and then edit the name with the old client. Keep the nickname.
3. Read a row saved before the upgrade and show a useful default for the added field.

## Hints

- Add the new field before requiring any client to send it.

## Extra challenge

Report how many clients still use the old format.
