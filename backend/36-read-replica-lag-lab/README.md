# 36. Read Replica Lag Lab

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Build a test service that shows and handles delays between copies.

## Sample setup

Use a primary store and a read copy that applies updates five seconds later.

## Build and check

1. Write a new record. Show that an immediate read from the copy may still show the older view.
2. Read through a mode that asks for the new revision. Return it or report that the copy is still behind.
3. Stop the copy's updates, then restart them. Check that the delay goes back down.

## Hints

- Track which revision each copy has applied.

## Extra challenge

Route time-sensitive reads to the primary when the copy is behind.
