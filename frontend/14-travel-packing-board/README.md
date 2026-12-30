# 14. Travel Packing Board

Build a two-list board that helps a traveller see what is packed and what is still waiting.

**Time:** about 8–12 hours

Before you start, you should know how to show lists from data, handle pointer or drag events, and save data in the browser.

## What to build

- Show “To pack” and “Packed” lists with item counts. An empty list says “Nothing here” and still accepts items.
- Let users drag an item to any position in either list. Dropping outside both lists changes nothing.
- Give each item buttons to move up, move down, move to the other list, and delete. Moving to the other list puts it at the end. Disable moves past the top or bottom.
- After a keyboard move, keep focus (where key presses go) on the moved item, and make it visible.
- Add new items to the end of To pack. Trim outer spaces. Reject a blank name, one over 30 characters, or one already in either list, ignoring letter case.
- Save both lists and their order. Keep empty lists empty after a reload. If saved data cannot be read, restore the starting items.
- At 360 pixels wide, stack the lists without sideways scrolling. Buttons must work without dragging.

## Sample items

| List | First | Second | Third |
| :--- | ---: | ---: | ---: |
| To pack | Tent | Torch | Socks |
| Packed | Map | | |

## Build and check

1. Drag Torch above Map. To pack should read Tent, Socks, and Packed should read Torch, Map. Then drag Socks above Tent.
2. Using only the keyboard, move Tent up, then to the other list. To pack should read Socks. Packed should read Torch, Map, Tent. Focus should follow Tent each time.
3. Move Map to the other list and reload. Expect Socks, Map in To pack, and Torch, Tent in Packed. Try adding three spaces, then `map`; reject both. Add `Hat`, making To pack read Socks, Map, Hat.
4. Move Socks, Map, then Hat to Packed. To pack should say “Nothing here”, and reload should not change that. Drag Hat into the empty list, then delete it. Check the page at 360 pixels wide. Damage the saved data with the browser's developer tools and reload. The four starting items should return.

## Hints

- Make dragging and buttons call the same “move item” action.
- Give each item an ID that does not change when it moves.
- Removing an item first can shift the position where you meant to insert it.

## Extra challenge

Let users keep a separate pair of lists for each traveller.
