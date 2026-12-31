# 18. Adaptive Tablet Notebook

Build a notebook showing list and editor side by side on wide screens, and one at a time on narrow ones. It helps someone who moves between phone, tablet and split screen without losing their place.

**Time:** about 12–16 hours

Before you start, you should know how to move between screens, build flexible layouts and save data.

## What to build

- Width under 700 logical units (size that ignores pixel density) shows one screen. From 700, show two panes. With nothing selected, the right pane says **Select a note**.
- Resizing and rotating keep the selection, search text and drafts.
- Typing creates a **draft** for that note. It shows **Unsaved** in the list until **Save** or **Discard**. A draft equal to the saved text is not unsaved.
- Sort by last saved date, newest first, then title A–Z. Drafts do not move notes.
- Search title and saved text, ignoring case. The open note stays open even when filtered out.
- Delete asks first. In two panes, select the next visible note, else the previous, else none. In one-screen mode, return to the list with none selected. One-screen Back also clears the selection.
- Drafts and selection survive restart.
- A test setting can force the layout width and today's date.

## Sample notes (year 2027)

| Title | Saved | Text |
| :--- | ---: | ---: |
| Oak | 5 May | Water the oak tree |
| Ash | 9 May | Ash wood shelf |
| Pine | 9 May | Buy pine nuts |
| Elm | 2 May | Call Elmer |
| Fig | 7 May | Fig jam recipe |
| Yew | 1 May | Trim the yew hedge |
| Lime | 9 May | Lime juice, two |
| Teak | 4 May | Oil the teak table |
| Birch | 8 May | birch syrup notes |
| Cork | 3 May | Cork board for desk |

## Build and check

1. At 390 the order is Ash, Lime, Pine, Birch, Fig, Oak, Teak, Cork, Elm, Yew. Open Oak, add ` daily`, press Back. Oak is Unsaved, in the same place.
2. At 700 the right pane says Select a note. Select Oak: the draft is there. At 699 only Oak's editor shows. At 820 both show. Select Ash: it has no draft.
3. Set 10 May, save Oak: it moves to the top. Type in Elm, then erase it: no Unsaved mark. Search `tr`: Oak, Yew. Select Yew, then search `fig`: the list shows Fig, the editor keeps Yew.
4. Clear search. Select and delete Lime: Pine is selected. Delete Yew: Elm is selected. Search `tr`, delete Oak: none selected. Clear search: seven notes. Select Ash, add `!`, force-close and reopen: Ash and its draft are there. At 390 its editor shows; Back shows seven notes.

Then, without the forced width, try a tablet emulator or simulator, and resize or rotate it.

## Hints

- Keep selection and drafts outside the layout. Both layouts read them.
- Use the space your app actually has, not the device model.

## Extra challenge

Add keyboard shortcuts for next note and Save.
