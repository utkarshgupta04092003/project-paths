# 34. Offline Trail Map

Build a trail map that helps a hiker save chosen areas and still read them where there is no signal.

**Time:** about 14–20 hours

Before you start, you should know how to draw lines from coordinates, load a data file, save data in the browser, and switch your browser to offline mode with its developer tools.

## What to build

- List both areas as “Saved” or “Not downloaded”. Fetch each area's separate data file only through its “Download” button.
- Mark an area “Saved” only after its data is stored. An unsaved area opened offline says a download is needed. A failed download says it needs a connection and keeps other areas.
- After one online visit, the page itself must open offline, including after a reload. Downloading again must not create a second copy.
- Draw an open saved area with named trails and its trailhead (starting point). Selecting the trailhead shows its details. Selecting a trail shows its length in kilometres, to one decimal.
- Offer zoom levels 1, 2 and 4, starting at 1 with the whole area visible. Disable zoom buttons at the limits. At higher levels, let users move the view.
- Search trail names in all saved areas, ignoring letter case. Choosing a result opens its area and highlights the trail. Show “No saved trail matches” when none match.
- Support zoom, movement, search and selection by keyboard. At 360 pixels wide, the page must not scroll sideways.

## Sample areas

Each area is 1000 by 1000 metres. Points are metres across, then down, from the top left. Join them with straight lines.

| Area and trail | Points in order |
| :--- | :--- |
| Pine Hollow: Fern Loop | (100,100), (400,100), (400,500), (100,500), (100,100) |
| Pine Hollow: Creek Path | (400,100), (700,500) |
| Stone Ridge: Falcon Trail | (200,800), (800,800), (800,200) |
| Stone Ridge: Old Quarry Way | (200,800), (500,400) |

Trailheads: Pine Hollow has “North Gate” at (100,100), with “Water tap, 6 bike racks”. Stone Ridge has “Quarry Lot” at (200,800), with “Picnic table, no water”.

## Build and check

Serve the files from a local address such as `http://localhost`, which most offline features need.

1. Download Pine Hollow only and open it. Fern Loop should be 1.4 km and Creek Path 0.5 km. North Gate should show its details.
2. Go offline and reload. Pine Hollow should open. Zoom to 4, move the view, and check that zoom-in is disabled. Search `PATH` and choose Creek Path. Search `falcon` and check for no saved match.
3. Still offline, open Stone Ridge. It should say a download is needed. Press “Download”. It should fail and remain “Not downloaded”. Pine Hollow must still work.
4. Go online, download Stone Ridge, then go offline and reload. Falcon Trail should be 1.2 km and Old Quarry Way 0.5 km. Using only the keyboard, search `falcon`, open it, and zoom. Check the page at 360 pixels wide.

## Hints

- The page's own files and the area data are two things to save.
- A service worker (a browser script that can answer requests offline) is one option.
- Convert metres to screen positions in one place.

## Extra challenge

Show the saved size of each area and allow removal.
