# 10. Shared Shopping List App

Build a phone app and server where housemates edit one shopping list, even while offline. It helps them shop without losing each other's changes.

**Time:** about 30–40 hours

Before you start, you should know how to build sign-in and permissions on a server, save data on a phone, send web requests, and test two devices or emulators.

## What to build

- Test users can sign in and create lists. An owner adds or removes members by username. Items have a name, a quantity of 1–99 and a checked mark.
- Show unchecked items before checked ones, keeping the order the server received their additions. Mark matching names (ignoring case and outer spaces) as **Possible duplicate**.
- While online, another open phone shows changes within 5 seconds. Offline changes appear at once on their own phone, survive app restarts and later send in order.
- Send changes to `POST /lists/{id}/changes`, each with a unique change ID. It adds an item, deletes one, or sets one field. A repeated ID returns `200` without applying again.
- For the same field, the change the server receives last wins. Different fields both remain. Deletion wins: later edits to that item return `200` and do nothing.
- `GET /lists/{id}` returns the list. Both routes return `401` without sign-in and `403` for non-members. An empty name or bad quantity returns `400`.
- A `403` removes that list and its waiting changes from the phone, with a message. A `400` drops only that change, with a message. Connection failures keep changes. Server data survives restarts.
- A test screen shows sent change requests.

## Sample data

Create made-up accounts Mira, Dev and Noor. Mira owns `Flat groceries` and adds Dev. Add Milk 1, Bread 1, Eggs 6 and Apples 4, in that order.

| Offline action | Mira | Dev |
| :--- | ---: | ---: |
| 1 | Set Milk to 2 | Set Milk to 3 |
| 2 | Check Bread | Rename Bread to Brown bread |
| 3 | Delete Eggs | Set Eggs to 12 |
| 4 | Add Coffee 1 | Add coffee 2 |

## Build and check

1. Mira creates the list and adds Dev, who opens it on another device. Mira adds the four items, and Dev sees them within 5 seconds. Noor's direct request to read it gets `403`; a request without sign-in gets `401`.
2. Put both phones offline and do each person's actions. Force-close Dev's app and reopen; his changes remain.
3. Reconnect Mira and wait until sent, then reconnect Dev. Both show: Milk 3, Apples 4, Coffee 1, coffee 2, then checked Brown bread 1. Eggs is gone. Both coffees are marked. Mira sets Milk to 5. Directly resend Dev's Milk change: `200`, and Milk stays 5.
4. Send quantity 0 as Dev: `400`. Take Dev offline and add Tea. Mira removes Dev. Reconnect him: the list disappears with a message, and Mira has no Tea. His direct change gets `403`. Restart the server: Mira's list remains. Check large text and screen-reader checkbox labels.

## Hints

- Store waiting changes, not a whole replacement list.
- Let the server's arrival order decide. Phone clocks may disagree.
- Refresh server data, then show still-waiting changes on top.

## Extra challenge

Show who last changed each item.
