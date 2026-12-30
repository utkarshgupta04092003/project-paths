# 19. Community Workshop Waitlist

Build a booking site that offers a freed workshop seat to the next person waiting. It helps staff fill seats fairly and see when each offer runs out.

**Time:** about 24–32 hours

Before you start, you should know how to save related records, work with times and deadlines, and stop two requests from taking the same seat.

## What to build

- A person can reserve a free seat or cancel their own reservation. When no seat is free, they can join the waitlist and see their position. Nobody can be booked, offered, or waiting twice.
- A cancelled seat is offered to the first person waiting, who leaves the waitlist. The seat is held for them. With nobody waiting, it is free.
- The offered person can accept or decline within 24 hours. At the deadline or later, the offer is **Expired**.
- A declined or expired seat goes to the next person. The new 24 hours start at the moment of declining, or at the old deadline, even if nobody had the site open.
- Staff see reservations, the waitlist, the current offer and deadline, and past offers with their results.
- The server enforces these rules, even for simultaneous actions.
- Tests can set the server's clock. Everything stays after a reload or restart.

Use simple test accounts: Sam (staff), and Asha, Ben, Lee, Noor, and Omar.

## Sample workshop

| Workshop | Starts | Seats | Reserved | Waitlist, in order |
| :--- | ---: | ---: | ---: | ---: |
| Bread basics | 2027-10-16 10:00 | 2 | Asha, Ben | Lee, Noor |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. At 2027-10-01 09:00, Ben cancels. Lee has an offer ending 2027-10-02 09:00, and Noor is first in line. Ben's repeat cancel is refused. From Noor's session, send a request straight to the server (skipping the page) to cancel Asha's reservation. It is refused.
2. At 2027-10-02 08:59, Lee still has the offer. At 09:00 it is Expired, and Noor has an offer ending 2027-10-03 09:00. Lee's attempt to accept is refused.
3. Noor accepts while, at the same moment, you send Omar's reservation straight to the server. Noor gets the seat and Omar is refused. Asha and Noor are reserved.
4. Omar joins the waitlist, then Lee. Asha cancels. Omar declines, and Lee has an offer ending 2027-10-03 09:00. Set the clock to 2027-10-05 09:00 and restart the server. Lee's offer is Expired and one seat is free. Ben and Omar reserve it at the same moment. Exactly one succeeds.

## Hints

- A held seat is neither reserved nor free.
- Could the server bring overdue offers up to date before it reads or changes a workshop?

## Extra challenge

Let staff extend an open offer, and record who extended it and the old and new deadlines.
