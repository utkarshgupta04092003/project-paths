# 14. Notification Preference Router

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Match each message with the channels a user chose.

## Sample setup

Use Asha with email only and Dev with in-app messages only. Mark announcements as optional.

## Build and check

1. Send a test announcement and record the selected channel for each user.
2. Turn announcements off for Asha and check that a second announcement goes only to Dev.
3. Ask for a channel the user has not enabled. Record why it was skipped.

## Hints

- Separate topic choices from channel choices so each can be checked.

## Extra challenge

Add a daily digest preference using demo messages.
