# 35. Product Return Portal

Build a portal where buyers ask to return items and staff record what happens. It helps both sides follow each return without refunding the same item twice.

**Time:** about 20–26 hours

Before you start, you should know how to link orders to their owners, move records between states, and calculate with dates.

## What to build

- A buyer can request a return of one or more units from their own delivered order, with a reason. The last allowed day is 30 days after delivery.
- Eligible units are units bought minus units in every return that is not Cancelled. Zero or too many units are rejected.
- A new return is **Requested**. The buyer may cancel it in this state.
- Staff mark a Requested return **Received**. Then they inspect it: Good makes it **Refunded**; Damaged requires a note and makes it **Rejected**. No step may be skipped or repeated.
- A refund is only a record: units times unit price, in pretend credits.
- Buyer and staff see each return's state and dated history. Buyers see only their own.
- The server enforces these rules, even for simultaneous requests. Staff can set a demo date used as "today". It and all records stay after a reload or restart.

Use test accounts Tara and Owen (buyers) and Sana (staff).

## Sample orders

| Order | Buyer | Item | Units | Unit price | Delivered |
| :--- | ---: | ---: | ---: | ---: | ---: |
| O-100 | Tara | Mug | 2 | 200 | 2027-06-01 |
| O-101 | Owen | Lamp | 1 | 500 | 2027-05-11 |
| O-102 | Owen | Clock | 1 | 300 | 2027-05-10 |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. Set the date to 2027-06-10. Tara requests one mug, "Chipped handle": call it return R1. One mug stays eligible. Owen can request the lamp, but not the clock. From Owen's session, send a request straight to the server (skipping the page) to read R1. It is rejected.
2. Tara's request for two mugs is rejected. In two sessions as Tara, request one mug in each at the same moment. Exactly one succeeds (R2). No mugs are eligible. Tara cancels R2, so one is eligible again.
3. From Tara's session, send a request straight to the server to mark R1 Received. It is rejected. Sana cannot inspect R1 yet. She marks it Received, then Good. R1 is Refunded for 200 credits, and Tara cannot cancel it.
4. Tara requests one mug again (R3). Sana marks it Received. Damaged with no note is rejected. With "Handle broken after delivery", R3 is Rejected. No mugs are eligible. Restart the server: R1 is Refunded, R2 Cancelled, R3 Rejected, and Tara's refunds total 200 credits.

## Hints

- Calculate eligible units from the saved returns.
- Draw the states and write who may take each arrow.

## Extra challenge

Add an exchange path that reserves a replacement item from a small stock.
