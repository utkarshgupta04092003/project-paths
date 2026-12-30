# 35. Browser File Comparison Tool

Build a comparison tool that helps an editor see what changed between two long text files without uploading them anywhere.

**Time:** about 12–16 hours

Before you start, you should know how to read a chosen file in the browser, split text into lines, and compare lists with loops.

## What to build

- Let users choose an old file and a new file. Read them only in the browser. Ask for both before comparing, and compare again when either changes.
- Match whole lines, keeping as many unchanged lines as possible in their original order. Letter case and spaces matter. Treat both common line-ending styles alike, and ignore one final line break.
- Group neighbouring differences into one section. Label it “Added” if only new lines appear, “Removed” if only old lines disappear, or “Changed” if both happen.
- Show two panes with original line numbers. Use blank rows so unchanged lines stay level. Scrolling one pane vertically moves the other.
- Offer “Previous change” and “Next change”, with a counter such as “1 of 3”. Start at section 1. Disable a button at either end.
- If lines match completely, including two empty files, show “No changes”.
- Support keyboard use. Mark changes with text or symbols, not colour alone. At 360 pixels wide, each pane may scroll sideways, but the page must not.

## Sample files

Generate `old.txt` with 1,000 lines, from `Line 0001: stock is fine` to `Line 1000: stock is fine`.

Make `new.txt` from it:

- Add `Added: check the north door` after line 0100.
- Remove line 0500.
- Replace line 0900 with `Line 0900: stock is low`.

Also make these small files. Each word is one line.

| File | Lines |
| :--- | :--- |
| `fruit-old.txt` | apple, banana, cherry, date |
| `fruit-new.txt` | banana, cherry, elderberry, date, fig |

## Build and check

1. Load the large files. Find three sections in order: Added at new line 101, Removed at old line 500, and Changed at old and new line 900. Old line 1000 and new line 1000 should be level.
2. Using only the keyboard, move to section 3 and back to 1. The counter should follow, both panes should show the section, and the end buttons should disable correctly.
3. Load `old.txt` on both sides and check for “No changes”. Then swap the original pair. The sections should now be Removed, Added, Changed.
4. Load the fruit files. Expect Removed `apple`, Added `elderberry`, and Added `fig`. Compare an empty old file with `fruit-old.txt` and check for one Added section of four lines. Check the page at 360 pixels wide.

## Hints

- Look up “longest common subsequence”: the longest set of lines both files share in the same order.
- Build one list of paired rows, then draw both panes from it.
- Store where each section starts.

## Extra challenge

Add an option to ignore changes in spaces and tabs.
