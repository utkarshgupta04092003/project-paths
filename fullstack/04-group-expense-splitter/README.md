# 04. Group Expense Splitter

Build an app that helps friends track shared expenses and see who owes money to the group.

**Time:** about 10–14 hours

Before you start, you should know how to build web forms, save related records, and test calculations.

## What to build

- Create a group with at least two named members. Add expenses with a description, payer, positive amount, and the members who share that expense. The payer can be included in the split.
- Use whole rupees. For this version, accept only amounts that divide evenly among the selected members.
- For each member, show what they paid, their share, and the difference. A positive difference means the group owes them money. A negative difference means they owe the group.
- Let users edit or remove an expense and see the balances update. Save the group and its expenses on the server.
- Reject an expense with no people selected, repeated members, or a payer or participant outside the group. Show the problem in the form and keep the saved balances as they were.

## Sample group

Mira, Dev, and Noor share a ₹900 dinner paid by Mira and a ₹300 taxi paid by Dev. All three share both expenses.

## Build and check

1. Add the sample group and both expenses. Each member's total share should be ₹400. The balances should be Mira +₹500, Dev −₹100, and Noor −₹400. Their sum should be zero.
2. Change the taxi to ₹200 and select only Dev and Noor. Check that the new balances are Mira +₹600, Dev −₹200, and Noor −₹400.
3. Try changing the taxi to ₹201 while two people share it. Check that the app explains the problem and keeps the saved taxi at ₹200.
4. Remove the taxi and reload. Only dinner should remain and the balances should be Mira +₹600, Dev −₹300, and Noor −₹300.

## Hints

- Calculate balances from the saved expenses so edits and deletions are included.
- Test the calculation separately before showing the result on the web page.

## Extra challenge

Suggest simple transfers that settle the balances. Check that applying the suggested transfers leaves every balance at zero.
