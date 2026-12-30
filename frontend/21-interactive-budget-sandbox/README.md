# 21. Interactive Budget Sandbox

Build a monthly budget page that helps a student try different costs and see at once what is left.

**Time:** about 8–11 hours

Before you start, you should know how to build a form, draw simple bars from numbers, and save data in the browser.

## What to build

- Show the budget and one row for each cost. Let users change the budget and add, edit, or delete costs.
- Accept whole rupees, typed as digits only. The budget runs from 1 to 10,00,000 and a cost from 0 to 10,00,000. A cost name must not be blank or repeat another name, ignoring letter case and outer spaces. On bad input, show a message and keep the last valid values.
- Order rows by amount, largest first. Break ties by name, A to Z.
- Show the total cost and the money left. If costs are higher than the budget, show “Over by” and the difference.
- Give each row a bar and its share of the budget as a whole percent (round .5 upward). The bar's length is that share of the chart width, but never more than the full width.
- Save changes across reloads. With no costs, show “No costs yet”. A “Reset sample” button restores the sample.
- Make every control work with a keyboard. At 360 pixels wide, nothing should scroll sideways.

## Sample budget

The monthly budget is ₹2,000. Load these costs on the first visit only.

| Name | Amount |
| :--- | ---: |
| Rent | ₹800 |
| Food | ₹400 |
| Travel | ₹250 |
| Books | ₹150 |

## Build and check

1. Show the rows and totals. The order should be Rent, Food, Travel, Books, with shares of 40%, 20%, 13%, and 8%. The total should be ₹1,600, with ₹400 left.
2. Change Food to 800. Food should move above Rent, with ₹0 left. Change Food to 2100. Expect a total of ₹3,300, “Over by ₹1,300”, and 105% for Food with a full-width bar.
3. For Travel, try blank, `-50`, `12.5`, and `abc`. Try adding ` food ` as a new cost, then setting the budget to 0. All should be rejected, and the total should stay ₹3,300. Add Gifts at 0. It should appear last with 0%.
4. Reload and check for Food, Rent, Travel, Books, Gifts. Using only the keyboard, delete every cost. Check for “No costs yet” and ₹2,000 left, even after a reload. Press “Reset sample” and check for ₹400 left. View the page at 360 pixels wide.

## Hints

- Store only the budget and the costs. Work out totals, order, and bars from them each time.
- Keep the text being typed apart from the last accepted number.
- Write the number beside each bar, so the chart does not depend on size or color alone.

## Extra challenge

Let users save the current budget as a baseline and show how much each cost has changed since then.
