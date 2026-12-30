# 23. Interactive Fiction Narrator

Before you start, you should know how to call a model, validate its output, and test it on a fixed set of examples.

## What to build

Generate scenes while the app tracks choices, items, and rules.

## Sample setup

Use a fictional museum story with two rooms, a locked door, and a key in the lobby.

## Build and check

1. Let the model describe the first scene while the app stores the player's room and items.
2. Choose to pick up the key and open the door. Check that the next scene reflects both changes.
3. Try opening the door in a new game before picking up the key. Keep it closed even if the narrator suggests otherwise.

## Hints

- Let the app decide moves and inventory. Send the updated state to the narrator.

## Extra challenge

Add a way to save and resume at an earlier scene.
