# 22. Study Group Whiteboard

Build a shared drawing board that updates across browsers and shows who is drawing. It helps a study group sketch ideas together.

**Time:** about 18–26 hours

Before you start, you should know how to draw lines in a browser, send live updates from a server to open pages, and check a user's role.

## What to build

- Signed-in users open one board, Plant Notes, 800 by 500 units. Members draw strokes (one line from pointer down to pointer up). Viewers only watch.
- A stroke has a unique ID, author, color (black, green, or blue), and 2–500 points on the board. The server rejects others.
- New strokes appear on other open pages within 2 seconds, without a reload. Show the total stroke count. Sending an ID that is already saved adds nothing.
- List each person who has the board open once, even with two tabs. Remove them within 10 seconds after they leave or disconnect.
- Mark a member as **drawing** while their pointer is held down. Clear the mark on release, or within 10 seconds if they disconnect.
- A disconnected page says so and blocks drawing. On reconnect, it loads the current board with each stroke once.
- Saved strokes stay after a restart.

Use simple test accounts: Ana and Bo (members), and Vic (viewer). Add a test button that disconnects and reconnects a page.

## Sample strokes

Send these exact strokes with a test button or script. Each is a straight line between two points (x, y).

| ID | Author | Color | From | To |
| :--- | ---: | ---: | ---: | ---: |
| s1 | Ana | green | 100, 100 | 300, 100 |
| s2 | Ana | black | 100, 200 | 300, 300 |
| s3 | Bo | blue | 500, 100 | 500, 300 |
| s4 | Ana | black | 600, 400 | 700, 400 |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. Ana and Bo open the board. Each sees both names. Ana opens a second tab: she is still listed once. Close it: she remains. Send s1. Bo sees the green line without reloading, and both counts show 1.
2. Send s2 and s3 at the same moment. Both pages show three strokes. Ana holds her pointer still on the board, and Bo sees that she is drawing. She releases without moving: the mark clears and the count stays 3.
3. Disconnect Bo. Within 10 seconds, Ana's list drops him. Send s4. Reconnect Bo: he sees four strokes and is listed again. Send s1 again: both counts stay 4.
4. Vic opens the board and sees four strokes. From Vic's session, send a new stroke straight to the server (skipping the page). It is rejected. From Ana's session, send a stroke ending at 900, 100. It is also rejected. Restart the server: the same four strokes return, in the same colors.

## Hints

- Create each stroke's ID in the browser, before sending it.
- Saved strokes and who is present have different lifetimes. Store them differently.
- A browser may close without saying goodbye. A regular "still here" signal can help.

## Extra challenge

Let a member undo their own latest stroke without removing anyone else's.
