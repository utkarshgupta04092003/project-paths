# 20. Local Marketplace Sandbox

Build a practice market where sellers list items and buyers order them with made-up points. It helps a student learn safe checkout without real money.

**Time:** about 24–32 hours

Before you start, you should know how to check ownership on the server and update several records as one action (all succeed or none do).

## What to build

- A seller can save a listing as a draft, then publish it. It needs a title, a whole price of at least 1 point, and a whole stock of at least 1 to publish.
- Buyers see only published listings. A listing with no stock shows **Sold out**. Sellers can change the price and stock of their own listings.
- A buyer orders a quantity of at least 1. The server refuses it if stock or points are too low, or if the price differs from the one the buyer saw.
- A successful order lowers stock, moves points from buyer to seller, and records the price paid, all together.
- Each checkout has its own ID. Sending it again returns the first order without charging again.
- Buyers see their own orders; sellers see orders for their listings.
- The server enforces these rules, even for simultaneous orders. Everything stays after a reload or restart.

Use simple test accounts: Pia and Ravi (sellers, 0 points), and Asha, Ben, and Chen (buyers, 100 points each).

## Sample listings

Both belong to Pia.

| Listing | Price | Stock |
| :--- | ---: | ---: |
| Harbor postcard | 30 | 2 |
| Forest postcard | 120 | 5 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Pia saves Harbor as a draft. Buyers see nothing. From Asha's session, send an order for it straight to the server (skipping the page). It is refused. A price of 0 is refused. Pia publishes both listings, and buyers see both.
2. Asha's order for Forest is refused. She buys one Harbor, then sends the same checkout again. She has one order and 70 points; stock is 1. Pia changes Harbor's price to 40. Send Ben's order straight to the server with the old price, 30. It is refused. Ben buys at 40 and has 60 points. Harbor is Sold out, and Pia has 70 points.
3. Chen orders Harbor straight to the server. It is refused; stock stays 0 and Chen keeps 100. Asha's request to read Ben's order and Ravi's request to edit Forest are refused. Restart the server. Pia sees two Harbor orders, at 30 and 40.
4. Pia changes Forest to price 60 and stock 1. Asha and Chen buy it at the same moment. Exactly one succeeds, stock is 0, and Pia has 130 points. If Asha wins, she has 10 and Chen 100. If Chen wins, he has 40 and Asha 70.

## Hints

- What should an old order show after the listing changes?
- Think about two requests both reading "1 left".

## Extra challenge

Let a buyer cancel an order once, returning the stock and points.
