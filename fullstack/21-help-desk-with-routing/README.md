# 21. Help Desk With Routing

Build a help desk that sends each ticket (a request for help) to the right team. It helps requesters see who is handling their problem, even after it changes hands.

**Time:** about 16–22 hours

Before you start, you should know how to save related records, limit actions by role and team, and stop two requests from claiming the same record.

## What to build

- A requester files a ticket with a title, details, and topic. Title and details are required. The server picks the team: **Lighting** or **Heating** goes to Facilities, and **Password** goes to Accounts. Unknown topics are rejected.
- A ticket is **Open**, **In progress**, or **Closed**. Each team's inbox lists its tickets that are not Closed, oldest first.
- A staff member can claim an Open ticket of their own team, becoming its owner. If two claim at once, only one succeeds. Only the owner can close it.
- Any member of the current team can transfer a ticket that is not Closed to the other team, with a reason. It becomes Open with no owner. A missing team, the same team, or an empty reason is rejected and changes nothing.
- Each ticket keeps a history: filed, claimed, transferred (from, to, who, why), and closed.
- Requesters see only their own tickets and histories. The server enforces every rule.
- Everything stays after a restart.

Use simple test accounts: Uma and Theo (requesters), Priya and Marco (Accounts), and Lena and Jon (Facilities).

## Sample tickets

"Label" is just this guide's short name for a ticket.

| Label | Requester | Topic | Title | Details |
| :--- | ---: | ---: | :--- | :--- |
| Light | Uma | Lighting | Hall light is out | The light by Room 2 will not switch on. |
| Sign-in | Theo | Password | Cannot sign in | My password stopped working today. |
| Heater | Uma | Heating | Heater fee charged twice | I paid the heater fee two times. |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. File the three tickets in table order. Facilities lists Light, then Heater. Accounts lists Sign-in. Uma sees Light and Heater only. A ticket with an empty title is not created.
2. Lena and Jon claim Light at the same moment. Exactly one becomes owner. Jon tries to transfer Heater with no reason and gets an error. He transfers it with "This is a billing problem". Facilities now lists only Light. Accounts lists Sign-in, then Heater.
3. Priya claims Heater. Marco sends requests straight to the server (skipping the page) to transfer it to "Security" and to close it. Both fail: it stays In progress with Priya. Transferring Sign-in to Accounts also fails. From Jon's session, a direct request to claim Sign-in is rejected.
4. Priya closes Heater, so Accounts lists only Sign-in. From Theo's session, a direct request to transfer Sign-in to Facilities is rejected. Restart the server. Light is still In progress with the same owner, and Sign-in is Open. Uma sees Heater's history in this order: filed, transferred, claimed, closed.

## Hints

- Build both inboxes from each ticket's current team instead of keeping two lists.
- A claim should succeed only if the ticket is still Open at the moment of saving.

## Extra challenge

Add a demo clock and show how long each ticket stayed with each team.
