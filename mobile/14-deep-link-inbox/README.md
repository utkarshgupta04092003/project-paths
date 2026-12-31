# 14. Deep-Link Inbox

Build a fictional message inbox that opens the right message from a link. It helps a reader who taps a link and expects that message, even after signing in first.

**Time:** about 10–14 hours

Before you start, you should know how to move between screens, keep a sign-in state and save data.

## What to build

- Two test users, Tara and Omar, sign in by tapping their name. Each sees only their own messages, with an unread count.
- A **deep link** (a web-style address that opens a screen inside your app) has exactly this form: `myinbox://messages/ID`. The ID is digits only, with no leading zero. Ignore anything else, and leave the screen unchanged.
- When signed in, a valid link makes the **stack** (the screens Back walks through) exactly Inbox, then that message. The same link twice adds nothing. Back returns to Inbox.
- A missing ID, or another user's ID, shows **Message not found**, placed above Inbox. Do not reveal which case it is.
- When signed out, keep only the newest valid link. After sign-in, open it once if it is less than 10 minutes old. Otherwise show Inbox and **Link expired**. It survives a restart.
- Sign-out clears the stack and any waiting link. Opening a message marks it read.
- A test screen, reachable even when signed out, sets the clock, shows the stack, and has a box that handles a typed link exactly like a system link.

## Sample messages

| ID | Owner | Title | State |
| :--- | ---: | ---: | ---: |
| 12 | Tara | Seed order | unread |
| 18 | Tara | Choir time | unread |
| 25 | Tara | Bike keys | unread |
| 27 | Tara | Old receipt | read |
| 31 | Omar | Paint colours | unread |
| 44 | Omar | Book return | unread |

## Build and check

1. Signed out, force-close the app and send `myinbox://messages/12` from your computer (Android: `adb shell am start`; iOS simulator: `xcrun simctl openurl`). Sign-in shows. Sign in as Tara: message 12 opens. Back shows Inbox with 2 unread. Sign out and in again: Inbox only.
2. Send 18: stack is Inbox, 18. Send 18 again: unchanged. Send 25: Inbox, 25. One Back reaches Inbox. Unread is 0.
3. Send 31, then 99: each shows Message not found. Then send `myinbox://messages/012`, `.../abc`, `.../12/extra` and `myinbox://settings`: the stack never changes.
4. Sign out. At 10:00 send 12, then 31, then `.../abc`. Force-close, reopen, set 10:09 and sign in as Omar: 31 opens. Sign out, send 44, set 10:19 and sign in as Omar: Inbox only, with Link expired. His unread count is 1.

## Hints

- Send system links and typed links through one function.
- At launch, the link may arrive before your saved sign-in has loaded. Wait for both.
- A preview app that hosts your code may not accept your own link name. Read your toolkit's deep-link guide.

## Extra challenge

Let a link carry a word to highlight, and ignore it safely if the word is absent.
