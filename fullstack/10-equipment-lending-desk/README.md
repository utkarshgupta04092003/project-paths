# 10. Equipment Lending Desk

Build a lending desk where staff check equipment out and record how it comes back. It helps a club know who has each item and what is damaged.

**Time:** about 14–20 hours

Before you start, you should know how to save related records, compare dates, and limit actions by user role.

## What to build

- Staff can add items with a name and a unique tag (a short ID label). Each item is **Available**, **On loan**, or **Damaged**.
- Staff can lend an Available item with a due date later than today. An item has at most one open loan (not yet returned).
- Staff record each return as Good or Damaged, dated today. Damage needs a note. A Damaged item cannot be lent until staff mark it repaired.
- Staff see all items and loan history. Borrowers see only their own loans.
- Staff can set the app's demo date, used as "today". An open loan is **Overdue** when today is after its due date.
- The server lets only staff change records and enforces the lending rules, even for simultaneous requests.
- Items, loans, notes, and the demo date stay after a reload or restart.

Use simple test accounts: Jo (staff), and Asha and Ben (borrowers).

## Sample equipment

| Tag | Item | Starting status |
| :--- | ---: | ---: |
| CAM-1 | Camera | Available |
| TRI-1 | Tripod | Available |
| TRI-2 | Tripod | Available |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. As Jo, set the date to 2027-03-01 and add the three items. A second TRI-1 is rejected. Lend CAM-1 to Asha, due 2027-03-08. Asha sees one loan and Ben sees none.
2. On 2027-03-08 the loan is not Overdue. On 2027-03-09 it is. Return CAM-1 as Damaged with the note "Cracked screen". Restart the server. CAM-1 is still Damaged, and the history shows the return date 2027-03-09 and the note.
3. From Jo's session, send a request straight to the server (skipping the page) to lend CAM-1 to Ben, due 2027-03-16. It is rejected. Mark CAM-1 repaired, then make the same loan. It succeeds, and CAM-1's history has two loans.
4. In two sessions as Jo, at the same moment, lend TRI-1 to Asha in one and to Ben in the other, due 2027-03-16. Exactly one succeeds, and TRI-2 stays Available. Then, from Ben's session, send a request straight to the server to return CAM-1. It is rejected, and CAM-1 is still On loan to Ben.

## Hints

- Keep each loan as its own record so history is not overwritten.
- An item's condition and its current borrower are different facts.

## Extra challenge

List loans due within two days and overdue loans. Do not send real messages.
