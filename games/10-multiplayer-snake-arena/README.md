# 10. Multiplayer Snake Arena

Build an online snake match for two to four players. It lets friends compete in one shared arena while the server keeps the game fair.

**Time:** about 28–40 hours

Before you start, you should have built a snake game and know how to send live messages between a server and clients.

## What to build

- Players join by a unique, non-empty name and receive a private reconnect token (a secret key). Two to four play; later joiners, or joiners mid-round, watch.
- The server owns all game state and ticks every 150 milliseconds. Clients send only Up, Down, Left, or Right. It ignores reversals, bad messages, and attempts to steer another snake.
- Move all snakes together. A snake dies if its head leaves the arena, enters a body cell occupied after the move, or meets another head. Remove the dead afterwards.
- Food grows its eater by one at once and adds a point. Normal play places it on a random empty cell.
- The last snake alive gets a win. If all remaining die together, it is a draw.
- A disconnected snake moves straight. Reconnect with the token to resume. After 10 ticks away, remove it at the end of that tick.
- Win counts survive a server restart.
- A test-only server command pauses the clock and runs one tick.

## Sample setup

The arena is 20 by 12; `(0,0)` is top left.

| Seat | Head | Rest of body | Direction |
| :--- | ---: | ---: | ---: |
| 1 Asha | (2,2) | (1,2) (0,2) | Right |
| 2 Bo | (16,2) | (17,2) (18,2) | Left |
| 3 Cleo | (2,9) | (1,9) (0,9) | Right |
| 4 Dev | (16,9) | (17,9) (18,9) | Left |

Test food appears one at a time: `(5,2)`, then `(5,6)`.

## Build and check

Use separate browser sessions or client windows. Restart the round before each case. Send turns between ticks.

1. Join Asha and Bo. A second "Asha" is rejected. Send Left for Asha: after one tick she is at `(3,2)`. Step to tick 7: she has length 4; both heads meet at `(9,2)`, a draw.
2. Bo sends Down before tick 1 and Left before tick 2. Step to tick 8, have Asha send Down, then step. At tick 9 Asha enters Bo's body at `(10,3)`; Bo wins. Both screens agree.
3. Asha sends Up before tick 1 and Right before tick 2. Disconnect Bo before tick 1, step 5, reconnect with his token: his head is `(11,2)`. Disconnect again and step 10. At tick 15, Bo is removed; Asha wins.
4. Restart the server: Asha and Bo each have one win. Join all four and send nothing: all die at tick 7, a draw. A fifth client only watches. In a rules-only test (no winner), load one snake with head `(4,4)`, body `(4,5)`, `(5,5)`, `(5,4)`, facing Up; turn Right: it survives by following its tail.

## Hints

- Calculate every new head before changing any snake.
- Send full state each tick at first; optimize later.
- Keep the game rules free of network code so tests can run them directly.

## Extra challenge

Smooth movement on the client between server updates.
