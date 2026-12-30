# 30. Waitlist Offer Service

Build an API that offers a free seat to the next person waiting. It helps a class organiser fill the seat fairly without calling everyone.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, work with timestamps, and save related changes so that they happen together.

## What to build

- There is one seat. It starts `closed`. `POST /seat/release` frees it and returns `200`. If it is not closed, return `409` (conflict).
- `POST /waitlist` takes a `userId` and returns `201`, adding the person at the end. If they are waiting, hold the offer, or hold the booking, return `200` and change nothing. A blank ID returns `400`.
- When the seat is free and someone waits, give the first person an offer lasting 10 minutes. A person who joins while the seat is free and nobody waits is offered it at once.
- An offer expires when the time reaches `expiresAt`. The person leaves the list and may join again. The next offer starts at that expiry time, even if the server notices later.
- `POST /offers/{offerId}/accept` takes a `userId`. Apply these in order: `400` for a blank ID, `404` for an unknown offer, `403` for another person's offer, `410` (gone) if expired. Otherwise return `200` with a `bookingId`. Repeats, even simultaneous ones, return the same booking.
- `GET /state` returns `200` with `seat` (`closed`, `free`, `offered`, or `booked`), the current `offer` (`offerId`, `userId`, `expiresAt`) or `null`, the `waiting` user IDs in order, and the `booking` or `null`.
- Keep everything after a restart. Let tests set the current time, including at startup.

## Sample people

| User ID | Joins |
| :--- | ---: |
| noor | first |
| mira | second |
| dev | third |

## Build and check

1. Make an offer. At 10:00, add all three. Adding noor again returns `200`. At 10:05, release the seat. Noor is offered it until 10:15, and mira and dev wait. Releasing again returns `409`.
2. Expire it. At 10:15, the state shows mira's offer until 10:25. Noor accepting her old offer gets `410`. Mira using noor's offer ID gets `403`.
3. Accept once. At 10:20, send mira's acceptance twice together. Both return `200` with one booking ID. Restart. At 10:40, mira still holds the seat and dev still waits.
4. Catch up. Clear all data. At 11:00, add all three and release the seat. Stop the server and start it at 11:25. Dev's offer lasts until 11:30. At 11:30, the seat is `free` and nobody waits. Add noor: she gets `201` and an offer until 11:40.

## Hints

- Bring offers up to date before handling any request that depends on them.
- Several offers may have expired since you last looked.

## Extra challenge

Let a person leave the list, even while holding an offer. Pass the seat on at once.
