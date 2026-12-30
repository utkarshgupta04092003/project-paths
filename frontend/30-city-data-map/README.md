# 30. City Data Map

Build a map that helps residents of a made-up city compare neighborhood population and parks.

**Time:** about 12–16 hours

Before you start, you should know how to draw clickable shapes, filter and sort a list, and save settings in the browser.

## What to build

- Draw six districts on a 600 by 400 map, scaled to fit. Offer two measures, Population or Parks, with three color groups and a legend.
- Filter by area (All, North, South) and minimum population. Start with Population, All, and 0. Reject a blank, negative, or fractional minimum and keep the old one.
- Excluded districts turn grey with a pattern and cannot be selected. Missing values show “No data”, which differs from zero.
- List included districts with their value and group, highest first. Break ties by name, and put missing values last.
- Show the included district count, total population, and total parks, noting how many lack park data. With none, say “No districts match”.
- Select from the map or list. Highlight both and show details. Clear a selection that becomes excluded.
- Save measure and filters. Provide Reset. Support keyboard use, show groups without relying on color alone, and avoid sideways scrolling at 360 pixels.

## Sample districts

Each is a 200 by 200 square. Left and Top give its corner.

| District | Area | Population | Parks | Left | Top |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Ashford | North | 200 | 3 | 0 | 0 |
| Birchvale | North | 400 | 6 | 200 | 0 |
| Cedar Point | North | 600 | 3 | 400 | 0 |
| Dunmore | South | 800 | 0 | 0 | 200 |
| Elm Court | South | 300 | 4 | 200 | 200 |
| Fernhill | South | 500 | | 400 | 200 |

| Group | Population | Parks |
| :--- | ---: | ---: |
| Low | under 300 | 0–2 |
| Medium | 300–499 | 3–4 |
| High | 500 or more | 5 or more |

## Build and check

1. With Population, the list should read Dunmore, Cedar Point, Fernhill (all High), Birchvale, Elm Court (both Medium), Ashford (Low). Totals: 6 districts, population 2,800, parks 16, one without park data.
2. Choose Parks. The order should be Birchvale, Elm Court, Ashford, Cedar Point, Dunmore, Fernhill. Birchvale becomes High, and Fernhill shows “No data”.
3. Using the keyboard, select Dunmore on the map. Choose South and minimum 500. Dunmore stays selected; only it and Fernhill remain, with population 1,300 and parks 0, one without data. Choose North. The selection clears and only Cedar Point remains. Set 700 and check for “No districts match” and zero totals. Enter `-1`; 700 should remain active.
4. Reload and check for Parks, North, 700. Reset and check for all six in the step 1 order. View at 360 pixels wide.

## Hints

- Give each district one ID for its shape, row, and details.
- Work out the included districts once, then update everything from that result.

## Extra challenge

Add a “parks per 100 people” measure with its own groups.
