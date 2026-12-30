# 54. Live Caption Review Room

Build a room that plays a simulated caption stream while reviewers correct mistakes. It helps viewers read accurate text, including those who join late or lose connection.

**Time:** about 30–40 hours

Before you start, you should know how to push server updates to open pages, recover after disconnection, and check user roles.

## What to build

- A host moves a stream clock (in seconds) forward. A caption arrives when the clock reaches its start. It is highlighted as current from its start until just before its end.
- Viewers see arrived captions without reloading, within 2 seconds. Future captions are not sent to them.
- Reviewers can save a private draft correction, then publish it. It replaces only the text, keeps the times, and shows **Corrected**. Earlier text stays in history.
- Each caption starts at revision 1; publishing adds 1. A publish based on an old revision is rejected. Blank or unchanged text is rejected, as is a correction to a future caption.
- A returning viewer gets every arrived caption once, with its latest published text, and the current position.
- The server allows only the host to move the clock and only reviewers to draft or publish. The clock and corrections survive a restart.

Use simple test accounts: Hana (host) and Rita and Theo (reviewers). Vera views without signing in.

## Sample captions

| ID | Start–end (seconds) | Text |
| :--- | ---: | ---: |
| C1 | 0–5 | Welcome to the town garden talk. |
| C2 | 5–10 | Today we look at healthy soil. |
| C3 | 10–15 | Start with a small patch. |
| C4 | 15–20 | Add compost in early string. |
| C5 | 20–25 | Water it in the morning. |
| C6 | 25–30 | Thank you for listening. |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Set the clock to 12. Vera and Rita see C1–C3, with C3 current. Vera's page data does not contain C4.
2. Set it to 17. Rita saves a draft changing "string" to "spring". Vera still sees "string". Rita publishes. Within 2 seconds Vera sees "spring" marked Corrected. Restart the server: the clock is still 17 and the fix remains.
3. Disconnect Vera. Set the clock to 27. Rita changes C2 to "Today we look at rich soil." and publishes. Reconnect Vera. She sees six captions once each, C2 and C4 corrected, and C6 current.
4. Rita and Theo both open C5. Rita publishes "Water it in the early morning." Theo then publishes "Water it every morning." His is rejected as out of date; Vera shows Rita's text. From Vera's session, send a publish request straight to the server (skipping the page). It is rejected, and C5 stays at revision 2.

## Hints

- Give captions stable IDs and store revisions separately from their times.
- On reconnect, is replaying missed messages enough, or should the viewer load current state?

## Extra challenge

Let a reviewer adjust a caption's end time without overlapping the next caption.
