# 19. Webhook Delivery Service

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Send demo events, retry failures, and show what was delivered.

## Sample setup

Use two local demo receivers. Make one fail twice before it accepts an event.

## Build and check

1. Send a sample event and show each receiver's delivery status.
2. Retry the failed receiver and check that the successful one is not sent the event again.
3. Make one receiver fail beyond the retry limit. Record a final failure and keep processing other deliveries.

## Hints

- Save each receiver's attempt by event ID and receiver ID.

## Extra challenge

Add a manual retry for one failed delivery.
