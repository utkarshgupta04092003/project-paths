# 59. Marketplace Operations Sandbox

Build a pretend marketplace where buyers, sellers, and support staff handle shared orders. It helps students see how to keep stock and payments correct when replies get lost.

**Time:** about 45–60 hours

Before you start, you should know how to update related records together, limit data by user, and retry a call to another service safely.

## What to build

- A buyer orders items from several sellers. If any stock is short or the simulated payment declines, create no order and change no stock. Otherwise charge once and reduce stock. Repeating the same order request ID creates nothing new.
- Each order has one part per seller: New, Shipped, Refund pending, or Cancelled. Sellers see and act only on their parts.
- A seller can ship or cancel a New part. Cancelling requests one refund for that part. Only a confirmed refund makes it Cancelled and returns stock.
- If the reply is lost, show Refund pending and block shipping. Retry must find the same refund, not create another.
- A buyer can open a support case on a part. Only that buyer, its seller, and support can read or reply; support can close it.
- The buyer sees charged, refunded, and net credits. The server enforces rules; data survives restarts.

Use simple test accounts: Bo (buyer), Fay (Fern Goods), Pete (Pine Supply), and Sue (support). Build a fake payment provider with its own transaction list and three modes: succeed, decline, and record but lose the reply.

## Sample stock

| Item | Seller | Price (credits) | Stock |
| :--- | ---: | ---: | ---: |
| Mug | Fern Goods | 12 | 5 |
| Tray | Fern Goods | 20 | 3 |
| Candle | Pine Supply | 8 | 10 |
| Soap | Pine Supply | 5 | 4 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Bo orders 2 Mugs, 1 Tray, 3 Candles, and 1 Soap. With payment declining, nothing changes. Then succeed and send the order twice with one ID. There is one 73-credit charge. Stock is Mug 3, Tray 2, Candle 7, Soap 3. Fay sees her 44-credit part; Pete sees his 29.
2. Bo opens a case on Pine: "Please cancel." Fay cannot see it. Lose the next reply, then Pete cancels. His part is Refund pending, stock is unchanged, and the provider has one 29-credit refund. Shipping it is rejected.
3. Restore success and retry. Pine is Cancelled, Candle 10, Soap 4, still one refund. Bo sees charged 73, refunded 29, net 44. Sue replies and closes the case.
4. From Pete's session, send a request straight to the server (skipping the page) to cancel Fern's part: rejected. In two sessions as Fay, cancel it at the same moment. One 44-credit refund is added; Mug is 5 and Tray 3; Bo's net is 0. Ordering 4 Trays fails without a charge. Restart and check again.

## Hints

- Give each intended refund an ID before calling the provider.
- The app and provider can temporarily disagree. How will you bring them together?

## Extra challenge

Let buyers return shipped items and refund them after the seller confirms receipt.
