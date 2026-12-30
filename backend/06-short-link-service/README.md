# 06. Short Link Service

Before you start, you should know how to build an API, work with stored records, and send test requests.

## What to build

Create short links, handle link expiry, and count visits.

## Sample setup

Shorten two local demo URLs. Let one link expire after one hour.

## Build and check

1. Create a link and request it. Check that it redirects to the saved URL and counts one visit.
2. Open it again and check that the count is two after a restart.
3. Move the test clock past expiry. Return a clear expired response and keep the visit count at two.

## Hints

- Check expiry before increasing the count.

## Extra challenge

Allow users to create a custom link name and handle duplicate names.
