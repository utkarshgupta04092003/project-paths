# 55. Warehouse Order Desk

Build a desk that holds stock for orders, tracks packing, and records partial shipments. It helps coordinators and pickers avoid promising or sending the same unit twice.

**Time:** about 35–45 hours

Before you start, you should know how to update several records as one action, limit actions by role, and safely repeat a request.

## What to build

- Show each item's **on hand** (physically present), **reserved** (held for orders), and **available** (on hand minus reserved) counts.
- A coordinator creates orders, receives positive whole quantities, and reserves an order. Reserving holds as many still-needed units as are available. Receiving alone reserves nothing.
- A picker packs reserved units, then ships everything packed for one order as one shipment. Shipping lowers both on hand and reserved. Empty shipments and packing more than reserved are rejected.
- Show ordered, reserved, packed, and shipped counts per line. Order status is, in this priority: **Shipped** (everything sent), **Part shipped**, **Reserved** (all held), **Part reserved**, or **New**.
- Each shipment request has a unique ID. Repeating it returns the first shipment and changes nothing.
- The server enforces roles and counts, even for simultaneous requests. Data survives restarts.

Use simple test accounts: Cam (coordinator) and Pat (picker). Add a test switch that makes the server save the next shipment but return an error, imitating a lost reply.

## Sample stock and orders

| Item | Starting on hand | Order A: Oak Cafe | Order B: Elm Studio |
| :--- | ---: | ---: | ---: |
| Lamp | 1 | 1 | 0 |
| Kettle | 1 | 1 | 0 |
| Rug | 0 | 1 | 1 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Cam enters both orders and reserves A. A is Part reserved: Lamp and Kettle held, Rug waiting. Both held items show on hand 1, available 0. From Pat's session, send a request straight to the server (skipping the page) to receive one Rug. It is rejected.
2. Pat tries to pack the Rug: rejected. Pat packs Lamp and Kettle, turns on the lost reply, and ships. Retry with the same request ID. There is one shipment, S1. A is Part shipped, with 2 of 3 units sent. Lamp and Kettle have on hand 0. Restart and check again.
3. Cam receives one Rug. In two sessions as Cam, reserve A at the same moment. Rug shows on hand 1, reserved 1, available 0. Reserving B holds nothing, so B stays New.
4. Pat packs and ships A's Rug as S2. A is Shipped. Send S1's request again: it returns S1 and counts stay unchanged. Cam receives one Rug and reserves B, which becomes Reserved. From Pat's session, send a request straight to the server to pack two Rugs for B. It is rejected.

## Hints

- Which counts must change together?
- When should the browser make a new request ID, and when should it reuse one?

## Extra challenge

Hold stock at two warehouse locations and split an order's shipments between them.
