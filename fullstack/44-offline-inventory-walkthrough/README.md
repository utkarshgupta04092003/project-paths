# 44. Offline Inventory Walkthrough

Build a stock counting app that keeps working without a connection. It helps workers count shelves and lets a reviewer settle differing counts.

**Time:** about 35–48 hours

Before you start, you should know how to store data in the browser, make a page load offline (for example, with a service worker, a browser script that can serve saved files), and safely retry requests.

## What to build

- Each item has a recorded quantity and a **revision** (a number showing which version a worker saw), starting at 1.
- Workers can count items offline, after one online visit. A count is a whole number, 0 or more. It stores the device time, the revision seen, and a unique ID.
- Unsent counts show **Waiting to sync** and survive page reloads. They send when the connection returns, and retry after errors. Retries never create duplicates.
- Syncing creates a **Pending** count but does not change stock. The reviewer sees pending counts, grouped by item, with worker and device time.
- The reviewer can accept or reject. Accepting sets the quantity, raises the revision by 1, and marks other Pending counts for that item **Superseded**.
- A count arriving with an old revision is **Out of date** and can never be accepted. Device time never decides which count wins.
- The server lets only the reviewer decide, even with simultaneous requests. Server data survives a restart.

Use test accounts for Ana and Ben (workers) and Rosa (reviewer).

## Sample stock

| Item | Quantity | Revision |
| :--- | ---: | ---: |
| Notebooks | 10 | 1 |
| Pens | 25 | 1 |
| Folders | 8 | 1 |

## Build and check

Use a separate browser session (a window with its own sign-in) for each person. Go offline using your browser's developer tools.

1. Ana and Ben load the list, then go offline. Ana enters -1 for Notebooks and is refused, then enters 8. Reload: 8 is still Waiting to sync.
2. Ana reconnects. Rosa sees 8 Pending, while stock stays 10. Ben, still offline, enters 9. Add a test switch that saves the next count but returns an error. Turn it on and reconnect Ben. After his retry, Rosa sees one count of 8 and one of 9.
3. From Ben's session, send an accept request straight to the server (skipping the page). It is rejected. Rosa accepts 9: Notebooks becomes 9, revision 2, and Ana's count is Superseded.
4. Ana refreshes, then goes offline and counts Folders as 6. Ben counts 7 online, and Rosa accepts it. Ana reconnects: her 6 is Out of date and Folders stays 7. Next, Ana and Ben count Pens as 24 and 23. In two sessions as Rosa, accept both at the same moment. One succeeds, the other is Superseded, and Pens matches the winner at revision 2. Restart and check all stock.

## Hints

- Create each count's ID on the device, before the first send.
- Remove a waiting count only when you know the server has it.

## Extra challenge

Let Rosa request a recount and show that request to the worker.
