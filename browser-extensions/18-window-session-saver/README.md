# 18. Window Session Saver

Build an extension that saves all your open windows as a named session and brings them back later. It helps people switch between study subjects.

**Time:** about 12–16 hours

Before you start, you should know the windows and tabs APIs, asynchronous code and JSON.

## What to build

- Save records every normal, non-private window: tab order, address, title, pinned and active tab. Leave out your extension's own pages.
- A manager page lists sessions with window and tab counts and tab titles, and can restore, delete after confirmation, import and export.
- On import, trim names. Reject names that are empty or over 40 characters. If a name is already used, ignoring case, add ` (2)`, or the next free number.
- Restore into new windows and never close existing ones. Open only `http` and `https`; list other tabs as skipped. Do not create a window with nothing to open.
- In each window, pinned tabs come first, otherwise keeping order. Activate the first restored tab marked active, or else the first tab. Keep duplicate addresses.
- One failed tab must not stop the others. Report windows and tabs opened, and tabs skipped.
- Show titles as text. Permissions: only `tabs` (read addresses and titles) and `storage` (keep sessions).

## Sample import

Serve any small HTML page on port 8000 as `p.html`. Different query values (`?a`) give different addresses. `u` means address, `pin` pinned and `on` active.

```json
[
{"name":"Study","windows":[
 [{"u":"http://localhost:8000/p.html?a"},
  {"u":"http://localhost:8000/p.html?b","pin":true},
  {"u":"http://localhost:8000/p.html?c","on":true},
  {"u":"javascript:alert(1)"}],
 [{"u":"file:///notes.txt","on":true}],
 [{"u":"http://localhost:8000/p.html?d","on":true},
  {"u":"http://localhost:8000/p.html?d"},
  {"u":"http://localhost:8000/p.html?e","on":true,
   "title":"<img src=x onerror=alert(1)>"}]]},
{"name":" study ","windows":[[{"u":"http://localhost:8000/p.html?a"}]]},
{"name":"   ","windows":[]},
{"name":"Later","windows":[
 [{"u":"hello"},
  {"u":"http://localhost:8000/p.html?f"},
  {"u":"http://localhost:8000/p.html?g","pin":true},
  {"u":"http://localhost:8000/p.html?h","pin":true}]]},
{"name":"A session name that is far too long to be accepted","windows":[]},
{"name":"STUDY","windows":[]}
]
```

## Build and check

1. Import: 4 added, 2 rejected. Names are Study, study (2), Later and STUDY (3). Study shows 3 windows, 8 tabs. The odd title appears as text.
2. Restore Study: 2 windows, 6 tabs, 2 skipped. One window has b, a, c with c active. The other has d, d, e with the first d active.
3. Restore Later: 1 window, 3 tabs, 1 skipped. Order g, h, f, with g active. Restore STUDY (3): nothing opens.
4. Close extra windows. Make two windows with localhost tabs, one pinned, and save as `Now`. Restart the browser (in Firefox, reload the extension instead), then restore: order, pinned state and active tabs match. Export, delete `Now` and import the file: it returns. The manifest lists exactly the two permissions.

## Hints

- First turn a saved session into a restore plan. Check the plan before opening anything.
- A new window may already hold one tab.

## Extra challenge

Let the user choose which windows of a session to restore.
