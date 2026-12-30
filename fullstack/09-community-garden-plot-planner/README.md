# 09. Community Garden Plot Planner

Build a planner showing who has each garden plot and who is waiting. It helps a coordinator hand over plots fairly and keep a record.

**Time:** about 18–24 hours

Before you start, you should know how to save related records, show the same data in two views, and limit actions by user role.

## What to build

- Show plots on a simple map (a grid of boxes) and in a list. Both show **Empty**, **Offered**, or **Assigned**, with any member's name.
- The coordinator can assign an Empty plot and release an Assigned one. A member can hold only one plot or offer.
- A member with neither can join the waitlist once. The coordinator sees the joining order, and members see their position. Assigning a member a plot removes them from it.
- A released plot is offered to the first person waiting, who leaves the waitlist. With nobody waiting, it becomes Empty.
- The offered member can accept or decline. Declining offers the plot to the next person, or makes it Empty.
- Keep a history per plot of each assignment, release, offer, acceptance, and decline.
- The server enforces these rules, even for simultaneous actions. Everything stays after a reload or restart.

Use simple test accounts: Sam (coordinator), and Mira, Dev, Noor, and Lee (members).

## Sample plots

| Plot | Map position | Starting status |
| :--- | ---: | ---: |
| A1 | Top left | Empty |
| A2 | Top right | Empty |
| B1 | Bottom left | Empty |
| B2 | Bottom right | Empty |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Sam assigns A1 to Mira and B1 to Dev. Map and list agree, with A2 and B2 Empty. Assigning B1 to Lee, or A2 to Mira, is rejected.
2. Noor joins the waitlist, then Lee. Noor cannot join twice. Sam releases A1. It is Offered to Noor, and Lee is now first in line. Restart the server and check again.
3. Noor declines and Lee accepts the new offer. A1 is Assigned to Lee and the waitlist is empty. A1's history is: assigned to Mira, released by Sam, offered to Noor, declined by Noor, offered to Lee, accepted by Lee.
4. In two sessions as Sam, at the same moment, assign A2 to Noor in one and to Mira in the other. Exactly one succeeds. Then, from Lee's session, send a request straight to the server (skipping the page) to release B1. It is rejected, and Dev still has B1.

## Hints

- Let the map and list read the same data.
- Write down each allowed status change first.

## Extra challenge

Let waiting members ask for a sunny or shady plot, and offer plots to the first match.
