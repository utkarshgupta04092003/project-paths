# 53. Durable Event Broker Lab

Before you start, you should know how services share data and how to test them together when they fail.

## What to build

Store events, track reader positions, and recover after a broker restart.

## Sample setup

Publish five ordered messages to one demo stream. Create two readers.

## Build and check

1. Read the first three from reader A and only the first from reader B.
2. Restart the broker. Check that each reader can continue from its own saved position.
3. Stop right before a read is recorded as complete. Check that a repeated delivery uses the same ID.

## Hints

- Store stream records and reader positions separately.

## Extra challenge

Add retention and show when a reader needs a fresh snapshot.
