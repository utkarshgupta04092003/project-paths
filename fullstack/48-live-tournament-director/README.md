# 48. Live Tournament Director

Build a live tournament bracket with scores and clear rules for corrections. It helps organizers fix mistakes while spectators stay informed.

**Time:** about 35–48 hours

Before you start, you should know how to push live updates to pages, save linked changes as one action, and check roles on a server.

## What to build

- A four-team bracket has two semifinals and one final. Each match is **Not started**, **In progress**, or **Finished**. The final's winner is champion.
- A director starts matches, enters scores (whole numbers, 0 or more), and finishes them. A tied match cannot finish. The final can start only after both semifinals finish.
- Spectators need no sign-in. They see score, status, and team changes within 2 seconds, and load the current bracket after reconnecting.
- A correction to a Finished match needs a reason and cannot make a tie. History shows old and new scores.
- Before the final starts, a changed semifinal winner replaces the finalist. Afterwards, show a warning first. Confirming clears the final's score and result, resets it to Not started, and replaces the team. Cancelling changes nothing.
- A semifinal correction with the same winner leaves the final untouched.
- The server lets only the director change matches and rejects actions based on an outdated match state. Data survives a restart.

Use one director account, Noor.

## Sample matches

| Match | First team | Second team |
| :--- | ---: | ---: |
| Semifinal 1 | Comets | Owls |
| Semifinal 2 | Rivets | Tigers |
| Final | Winner of 1 | Winner of 2 |

## Build and check

Use separate browser sessions for Noor and a spectator. Add test Disconnect and Reconnect buttons for spectators. Scores below follow the listed team order.

1. Start both semifinals. Finish Semifinal 1 at 3–1. Starting the final is refused. A 2–2 finish for Semifinal 2 is refused. Finish it at 2–4. The final shows Comets against Tigers.
2. Correct Semifinal 1 to 1–3, reason "Scores reversed." The spectator sees Owls against Tigers and both scores in history.
3. Start the final at 0–0, then enter Owls 1, Tigers 0. Disconnect the spectator. Correct Semifinal 2 to 2–5: the final stays 1–0. Now try 5–4. Cancel the warning: nothing changes. Try again and confirm. The final is Owls against Rivets, Not started, with no score. Reconnect: the spectator matches.
4. From the spectator session, send a score change straight to the server (skipping the page). It is refused. Start the final. In two sessions as Noor, finish it at once, one with 2–1 and one with 1–2. Exactly one succeeds. The champion matches that score. Restart and check the bracket and history.

## Hints

- Work out finalists from semifinal results in one place.
- A warning helps the director, but the server must require confirmation too.

## Extra challenge

Let the director undo the last correction as a new history entry, following the same final-reset rule.
