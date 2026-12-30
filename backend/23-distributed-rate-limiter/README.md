# 23. Distributed Rate Limiter

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Share one request limit across several server instances.

## Sample setup

Use two server instances that share a limit of five requests per minute for one demo account.

## Build and check

1. Split five requests across the servers. Both should report the same remaining allowance.
2. Send two requests together when one slot is left. Accept only one.
3. Make the shared counter unavailable. Use a documented error rule rather than giving the account a fresh limit.

## Hints

- Update the counter as one operation in shared storage.

## Extra challenge

Add several limit windows and report which one stopped a request.
