# 17. Public Transit Route Viewer

Build a small route map that helps a rider travel between two stops and see where to change lines.

**Time:** about 12–16 hours

Before you start, you should know how to draw lines from positions, search connected data, and save a choice in the browser.

## What to build

- Draw each line through its stops in order, with its name. Lines run both ways. Label stops served by two or more lines “Transfer”.
- Let riders choose a start and destination. Highlight the best route and write out each line, change, and number of stops travelled.
- “Best” means fewest line changes, then fewest stops travelled. If still tied, compare the lines in travel order alphabetically; the earlier list wins.
- Ask for any missing choice. For matching stops, say “You are already there”. If disconnected, say “No route” and highlight nothing.
- If a line names an unknown stop, show that name in an error instead of routes.
- Save both choices across reloads.
- Choices must work with a keyboard. At 360 pixels wide, fit the map and text without sideways scrolling.

## Sample network

Positions are across then down on a 600 by 400 drawing. Keep this data in an editable file or in your code.

| Stop | Across | Down |
| :--- | ---: | ---: |
| Oak | 100 | 200 |
| Library | 300 | 200 |
| Market | 500 | 200 |
| Park | 300 | 80 |
| Clinic | 300 | 320 |
| Depot | 500 | 320 |

- Red: Oak, Library, Market
- Blue: Park, Library, Clinic
- Green: Market, Depot, Clinic

## Build and check

1. Draw the network. Only Library, Market, and Clinic should say “Transfer”.
2. Oak to Clinic should use Red, change at Library, then Blue: 2 stops. Oak to Depot should change once at Market: 3 stops. Depot to Library ties at one change and 2 stops, so expect Green then Blue through Clinic.
3. Remove Library from Blue's list and reload. Oak to Clinic should use Red then Green through Market: 4 stops. Also remove the Green line and reload. Expect “No route”.
4. Restore both edits and reload. Oak and Clinic should remain chosen, with the Library route. Using only the keyboard, choose Oak for both and check the message. At 360 pixels wide, check the map and text. Add `Zoo` to Red's list and reload; the error should name it.

## Hints

- Stops can be points and neighbouring stops can be connections.
- Your search must know which line you are already riding.
- Compare changes before counting stops.

## Extra challenge

Add a short walking link between two stops and show it in directions.
