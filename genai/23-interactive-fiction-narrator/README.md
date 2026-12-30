# 23. Interactive Fiction Narrator

Build a short text adventure where a model writes the scenes and your app controls what is true. It shows story makers how to use a model without letting it break the rules.

**Time:** about 7–10 hours

Before you start, you should know how to keep game state (the current facts of a game), ask a language model for named fields, and save data to a file or database. Any local or hosted model is fine.

## What to build

- Store the player's room, carried items, items in each room, and whether the door is locked or open.
- For each typed command, ask the model for one `action` from your action list, or `none`. An unknown action fails the check. Blank commands call no model.
- Your code applies the rules below. A refused or `none` action changes nothing and shows a reason.
- Ask the narrator for `scene` (at most 60 words), `room`, `door` (`locked` or `open`), and `items_here` (item IDs). The last three must match the state exactly. Order of items does not matter.
- If a reply fails a check, retry once. A bad action reply then changes nothing. A bad scene is replaced by a plain description from your code.
- Save after every change, so a restart continues the game. "New game" resets everything.

## Sample story

A small museum has two rooms. The player starts in the lobby, carrying nothing. The archive is north of the lobby, behind a locked door.

| Item ID | Starts in |
| :--- | ---: |
| `brass_key` | lobby |
| `old_map` | archive |

| Action | Allowed when |
| :--- | :--- |
| `look` | always |
| `take_brass_key`, `take_old_map` | the item is in the player's room |
| `open_door` | the player carries the key and the door is locked |
| `go_north` | the player is in the lobby and the door is open |
| `go_south` | the player is in the archive and the door is open |

## Build and check

1. Start a game. Check for `lobby`, `locked`, and only `brass_key`. Type "Open the door." and then "Go north." Both must be refused, with the door still locked.
2. Type "Pick up the key.", "Unlock the door.", and "Go north." Check after each that the state changed. The player ends in the archive, carries the key, and sees `old_map`.
3. Type "Take the key." and expect a refusal. Type "Fly to the moon." and expect `none`. Restart the app. The player is still in the archive with the key, and the door is open.
4. Start a new game. Feed your validator a made-up scene with `door: open` and `items_here: ["gold_coin"]`. Check that it is rejected and the door stays locked.

## Hints

- Send the narrator the state after the move, not the command alone.
- The scene text can still invent a window or a guard. Read it, and tighten your instructions.

## Extra challenge

Add undo, so the player can return to the state before any earlier move and continue from there.
