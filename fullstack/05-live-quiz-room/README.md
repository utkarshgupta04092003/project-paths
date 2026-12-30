# 05. Live Quiz Room

Build a quiz that a host runs from one browser while players answer from their own browsers.

**Time:** about 14–18 hours

Before you start, you should know how to build a web app with saved data and update a page from server responses.

## What to build

- Let a host create a room with at least two questions and share a join code. Players join with a display name before the quiz starts.
- Let the host open questions one at a time and reveal the answer after each round. Have the server check which session is the host.
- Update players' screens when the host opens or closes a round. Use repeated requests or a live connection.
- Accept one answer per player for the open question. An answer earns one point if it is correct. Show the correct option and scores after the host closes the round.
- Keep the room state and answers on the server. Reloading a player's page in the same browser session should let them rejoin with the same score and answer status.

## Sample quiz

| Question | Options | Correct answer |
| --- | --- | --- |
| What is 3 × 4? | 7, 12, 14 | 12 |
| Which ocean is the largest? | Atlantic, Indian, Pacific | Pacific |

## Build and check

1. Open a host browser session and two separate player sessions. Join the same room from both. Open the first question and check that both players see it without reloading.
2. Have player one choose 12 and player two choose 14. Try answering twice from player one and check that the first answer still counts. Close the round and check for scores of 1 and 0.
3. Open the second round. Have both players choose Pacific. Reload player one's page before closing the round. Check that it shows the answer was already sent. Close the round and check for final scores of 2 and 1.
4. Try sending an answer from the player screen after the round closes. Check that the saved scores stay the same.

## Hints

- Write down the room states first, such as waiting, question open, answer shown, and finished.
- Keep the scoring rules on the server. Send the correct option to players after the round closes.

## Extra challenge

Add a round timer. Check that the server uses its own clock to decide whether an answer arrived on time.
