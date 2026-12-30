# 23. Food Pantry Stock Coordinator

Build a stock tracker for rice bags at two pantry locations. It helps staff record donations and set bags aside without promising the same bag twice.

**Time:** about 16–24 hours

Before you start, you should know how to save records and history together, limit actions by role, and handle requests that change the same number.

## What to build

- Show each location's **On hand** (bags in the building), **Held** (reserved, not yet collected), and **Available** (On hand minus Held).
- The coordinator records donations and creates reservations for a household label at one location. Quantities are whole numbers of 1 or more. A reservation cannot exceed Available.
- A reservation is **Held**, then either **Picked up** or **Cancelled**. Both are final.
- Only a volunteer at that location can mark a pickup. It lowers On hand and Held by the reserved quantity. Only the coordinator can cancel, which lowers Held only.
- Keep a history per location of donations, reservations, pickups, and cancellations. Rejected requests change no stock and add no history.
- The server enforces all rules, even for repeated or simultaneous requests.
- Stock, reservations, and history stay after a reload or restart.

Use simple test accounts: Nia (coordinator), Omar (North volunteer), and Pia (South volunteer). All three can see both locations.

## Sample starting stock

Enter each row as the location's first donation.

| Location | Rice bags |
| :--- | ---: |
| North | 8 |
| South | 5 |

## Build and check

Give each person a separate browser session (a window with its own sign-in). Numbers below are On hand / Held / Available.

1. As Nia, reserve 3 bags at North for Household A. North shows 8 / 3 / 5 and South 5 / 0 / 5. Reserving 6 more at North is rejected, showing that 5 are available. A donation of 0 is also rejected.
2. Omar marks A picked up. North shows 5 / 0 / 5. Send the same pickup again straight to the server (skipping the page). It is rejected, and the numbers do not change.
3. Nia records a donation of 2 at South: 7 / 0 / 7. She reserves 4 at North for Household B: 5 / 4 / 1. From Pia's session, a direct request to mark B picked up is rejected. Nia cancels B: North returns to 5 / 0 / 5. Omar's attempt to pick up B fails.
4. In two sessions as Nia, at the same moment, reserve 4 at South for Household C in one and for Household D in the other. Exactly one succeeds: South shows 7 / 4 / 3. Restart the server. North is 5 / 0 / 5, with five history entries. South is 7 / 4 / 3, with three.

## Hints

- Available can be calculated, so it never needs to be typed in or saved separately.
- A button hidden on the page does not stop a direct request.
- What happens if stock changes between your check and your save?

## Extra challenge

Let the coordinator transfer bags between locations, with a send step and a receive step recorded at both ends.
