# 36. Public Issue Map

Build a map where residents report local problems and a moderator (content checker) reviews them. It helps neighbours see what has been reported and fixed.

**Time:** about 20–28 hours

Before you start, you should know how to save records with a history, limit what each visitor can read, and place items on a page using numbers.

## What to build

- A resident submits a title, category (Road, Light, or Litter), and point. Draw your own simple map: x goes 0–100 from the left, and y goes 0–100 from the top. Blank titles and points outside the map are rejected.
- A new report is **In review**. The moderator makes it **Open** or **Returned**, with a reason. The moderator can also mark an Open report **Fixed** or return it. Reject a decision if the report changed after the moderator loaded it.
- Only the reporter can edit a Returned report and resubmit it for review.
- Signed-out visitors see only Open and Fixed reports, without reporter names. Reporters also see their own reports in every state, with reasons and history.
- A category filter changes both the map and a list. They always show the same reports. With none, show "No reports".
- Map markers can be opened with a keyboard, and the page works at 360 pixels wide.
- The server enforces these rules, even for simultaneous decisions. Everything stays after a reload or restart.

Use test accounts Jay and Uma (residents) and Moss (moderator).

## Sample reports

| Report | Reporter | Title | Category | Point (x, y) |
| :--- | ---: | ---: | ---: | ---: |
| P1 | Jay | Pothole by gate | Road | 20, 30 |
| P2 | Jay | Lamp out on path | Light | 70, 40 |
| P3 | Uma | Bags left by bench | Litter | 45, 80 |

## Build and check

Use separate browser sessions (windows with separate sign-ins).

1. Submit the three reports. A signed-out visitor sees "No reports". A point with x = 101 is rejected. From Jay's session, send a request straight to the server (skipping the page) to approve P1. It stays In review.
2. Moss approves P1 and P2 and returns P3 with "Say which bench". Visitors see P1 and P2. The Light filter shows only P2, and Litter shows "No reports". Uma sees the reason. A signed-out request straight to the server for P3 returns no details.
3. Uma changes the title to "Bags left by the pond bench" and resubmits. Moss approves it, marks P1 Fixed, and returns P2 with "Check the point". Visitors see P1 as Fixed and P3 as Open. The Light filter is empty. Jay still sees P2.
4. Jay moves P2 to 72, 40 and resubmits. In two sessions as Moss, at the same moment, approve it in one and return it in the other. Exactly one succeeds, and visitors see P2 only if approval won. From Jay's session, send an edit for P3 straight to the server. It is rejected. Restart; nothing changes.

## Hints

- Filter on the server before data reaches a visitor.
- One function can turn an x, y point into a position at any screen size.

## Extra challenge

Group markers that are close together and show how many each group holds.
