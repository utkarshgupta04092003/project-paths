# 07. Product Comparison Board

Build a page that helps a shopper compare desk lamps side by side and send that comparison to a friend.

**Time:** about 6–9 hours

Before you start, you should know how to show a list from data, respond to a button or checkbox, and read and change the query string (the part of a web address after `?`).

## What to build

- Show every lamp with a control to add or remove it. Allow up to three selected lamps. If someone tries a fourth, keep the current three and explain the limit.
- Show selected lamps in columns, in the order they were chosen. Put each feature on its own row. Show “Not listed” for a missing value.
- Keep the selected product IDs in the link, in order. Update the link after each change. A reload or new tab should show the same board.
- When reading a link, skip repeated and unknown IDs. Name each unknown ID in a message. Then keep the first three valid lamps, and say if any were left out because of the limit.
- With no lamps selected, show a message that explains how to add one.
- Make every control work with a keyboard. At 360 pixels wide, only the comparison area may scroll sideways.

## Sample lamps

| Name | ID | Price | Brightness levels | USB port | Warranty |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Dot | `dot` | ₹500 | 3 | No | 1 year |
| Arc | `arc` | ₹700 | 5 | Yes | 1 year |
| Beam | `beam` | ₹900 | 5 | Yes | 2 years |
| Clip | `clip` | ₹450 | 2 | No | |

## Build and check

1. Open the page with no IDs and check for the empty message. Select Dot, then Arc. The columns should read Dot, Arc, with prices ₹500, ₹700 and brightness levels 3, 5.
2. Copy the link into a new tab. Check for Dot, then Arc. Remove Dot and reload. Only Arc should remain.
3. Add Clip, then Beam. The order should be Arc, Clip, Beam, and Clip's warranty should say “Not listed”. Try adding Dot. Check that the three stay and the limit is explained. Repeat one add and remove using only the keyboard, then check the page at 360 pixels wide.
4. Set the IDs in the link to `arc,moon,arc,dot`. Show Arc and Dot once each, and say that `moon` is unavailable. Then use `dot,arc,beam,clip`. Show Dot, Arc, Beam, and explain that Clip was left out.

## Hints

- Save product IDs in the link, not product details. The page can then show the latest data.
- Let one list of selected IDs control both the board and the link.
- Check the link's IDs against your data before showing anything.

## Extra challenge

Add a switch that hides rows where all selected lamps have the same value. Explain what happens when only one lamp is selected.
