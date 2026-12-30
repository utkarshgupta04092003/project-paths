# 37. Multi-Store Pickup Planner

Build a planner where a shopper reserves items at different stores and chooses when to collect them. It helps them notice sold-out items and changed pickup times.

**Time:** about 24–32 hours

Before you start, you should know how to update shared stock safely, use a test clock, and group several records into one order.

## What to build

- A shopper has at most one unfinished plan, with one part per store. Each part has an item, quantity, and pickup window (a time range for collection).
- Adding a part creates a **hold**: units are kept for 10 minutes. It expires when 10 minutes have passed. Available stock is total stock minus live holds and confirmed units. A hold for more than that fails without changing other parts.
- Confirm is all or nothing. Every part needs a live hold. Otherwise, name the failed store and confirm nothing. Other live holds keep their original expiry.
- A shopper can remove a part or try to hold an expired one again.
- Staff can change window times only at their own store. Affected shoppers see old and new times until they mark the change as seen.
- The server enforces these rules, even for simultaneous requests. A settable test clock controls expiry. Records and clock stay after restart.

Use test accounts Rosa and Theo (shoppers), Amir (Alder staff), and Bea (Birch staff).

## Sample stores (date 2027-07-05)

| Store | Item and stock | First window | Second window |
| :--- | ---: | ---: | ---: |
| Alder | 5 pens | A1: 10:00–11:00 | A2: 15:00–16:00 |
| Birch | 1 notebook | B1: 12:00–13:00 | B2: 17:00–18:00 |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. At 09:00, Rosa holds two pens (A1) and the notebook (B1). Three pens and no notebooks are available. Theo's notebook hold fails.
2. Set the clock to 09:10. Rosa's holds have expired. Theo holds the notebook (B2) and confirms. Rosa's Confirm is rejected. She holds her pens again, but the notebook fails at Birch. Confirm still fails and names Birch. She removes that part and confirms two pens.
3. Bea changes B2 to 18:00–19:00. Theo sees both times; Rosa sees no notice. From Amir's session, send a request straight to the server (skipping the page) to change B2. It is rejected. Amir changes A1 to 11:00–12:00. Rosa sees old and new times, and her order stays confirmed.
4. Three pens are available. At the same moment, Rosa and Theo each try to hold two pens in new plans. Exactly one succeeds, leaving one available. From Theo's session, send a request straight to the server to remove the pens from Rosa's confirmed order. It is rejected. Restart the server: both confirmed orders, the changed windows, and the live hold remain.

## Hints

- Ask what two requests can do between "check stock" and "save hold".
- Decide expiry from the clock when stock is read, not only with a timer.

## Extra challenge

Let staff add stock and show waiting shoppers that a sold-out item is available again.
