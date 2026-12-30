# 12. Club Membership Portal

Build a portal where members ask to renew and club staff approve. It helps staff see who is a member now, who has lapsed, and how each end date changed.

**Time:** about 16–22 hours

Before you start, you should know how to save related records, compare and add calendar dates, and check the signed-in user's role on the server.

## What to build

- Staff can set the app's demo date, used as "today". A membership is **Current** through its end date and **Expired** from the next day.
- Staff see separate Current and Expired lists, ordered by end date, earliest first. An empty list says so. Members see only their own end date and history.
- A member can ask to renew. A member can have only one **Pending** renewal; asking again is refused.
- Only staff approve a renewal. If the membership is Current, add one year to the end date. If it is Expired, set it to one year after today. One year after 29 February is 28 February.
- Each approval saves the old end date, new end date, and approval date. Approving the same renewal again changes nothing.
- The server enforces these rules, even for simultaneous requests. No money is involved.
- Members, renewals, history, and the demo date stay after a reload or restart.

Use simple test accounts: Jo (staff), and Lee, Arun, Mei, and Omar (members).

## Sample members

| Member | End date |
| :--- | ---: |
| Lee | 2027-05-31 |
| Arun | 2027-04-15 |
| Mei | 2028-02-29 |
| Omar | 2027-05-01 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Jo sets the date to 2027-05-01. Current shows Omar, Lee, Mei in that order. Expired shows Arun. Jo sets the date to 2027-05-02. Omar moves to Expired, which now shows Arun, then Omar.
2. Lee asks to renew, then asks again. Only one renewal is Pending. From Lee's session, send a request straight to the server (skipping the page) to approve it. It is refused. Jo approves it. Lee's end date is 2028-05-31, and history shows 2027-05-31 to 2028-05-31, approved 2027-05-02. Send the same approval again. The date and history do not change.
3. Arun asks to renew and Jo approves. Arun's end date is 2028-05-02. Current shows Mei, Arun, Lee. Expired shows only Omar. Restart the server and check again.
4. In two sessions as Mei, ask to renew at the same moment. One renewal is Pending. In two sessions as Jo, approve it at the same moment. Mei's end date is 2029-02-28, with one new history entry. From Arun's session, send a request straight to the server for Lee's history. It is refused.

## Hints

- Work out Current or Expired from the dates when you show the list.
- What should the server check at the moment it approves?

## Extra challenge

Let staff download a file listing the memberships that end in a chosen month.
