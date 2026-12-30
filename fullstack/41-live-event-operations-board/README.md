# 41. Live Event Operations Board

Before you start, you should know how to build and test a multi-user web app and handle failures across the browser and server.

## What to build

Send schedule changes to staff screens and recover when a screen reconnects.

## Sample setup

Use a fictional fair with Setup at 09:00, Doors at 10:00, and a staff-only note.

## Build and check

1. Open the board in two staff sessions. Move Doors to 10:30 and check that both screens update.
2. Disconnect one session and make another change. Reconnect and confirm the full schedule is current.
3. Check that the public view leaves out the staff-only note even when the board updates.

## Hints

- Give each update a version so a client can tell when it missed one.

## Extra challenge

Let staff acknowledge changes and show who has seen them.
