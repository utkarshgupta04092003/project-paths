# 01. Expense Dashboard

Build a page that shows how much someone spent and where their money went.

**Time:** about 4–6 hours

Before you start, you should know how to make and style a web page and respond when someone uses a control on it.

## What to build

- Show the date, description, category, and amount for each expense.
- Let users pick one month or select **All months**. Start with **All months** selected.
- Show the total spending and the total for each category. Use only the expenses shown on the page.
- If a month has no expenses, show a message and a total of ₹0. Leave the category list empty.
- Make the page easy to read on a phone. Users should be able to change months with a keyboard.

## Sample expenses

| Date | Description | Category | Amount |
| --- | --- | --- | ---: |
| 2026-05-03 | Lunch | Food | ₹120 |
| 2026-05-03 | Bus | Transport | ₹80 |
| 2026-05-11 | Groceries | Food | ₹300 |
| 2026-06-01 | Train | Transport | ₹150 |

## Build and check

1. Show the expense list and total. With **All months** selected, check for four expenses and a total of ₹650.
2. Add the month filter. May 2026 should show three expenses and ₹500. June 2026 should show one expense and ₹150.
3. Add category totals. May should show Food at ₹420 and Transport at ₹80. June should show only Transport at ₹150.
4. Pick April 2026. Check for the empty message, a ₹0 total, and no category rows. At a screen width of 360 pixels, check that you can read each expense without scrolling sideways. Change months using only the keyboard.

## Hints

- Pick the expenses for the selected month first. Use that same list for the total and the category totals.
- If the table is too wide on a phone, try showing each expense's details on separate lines.

## Extra challenge

Show two months side by side. Include categories that appear in just one of the two months.
