# 30. Waitlist Offer Service

Before you start, you should know how to work with queues or databases and test what happens when a service fails.

## What to build

Offer a newly free spot to the next person and expire unused offers.

## Sample setup

Use one free seat and a waitlist with Noor, Mira, and Dev in that order.

## Build and check

1. Offer the seat to Noor and record its deadline.
2. Let the offer expire. Check that Mira gets the next offer and Noor cannot accept the expired offer.
3. Send two acceptance requests for Mira's offer. Save one booking.

## Hints

- Keep the waitlist position and offer state separate.

## Extra challenge

Let users leave the waitlist while an offer is active.
