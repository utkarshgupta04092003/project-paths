# 55. Local Page Layout Editor

Build an editor that helps a club secretary lay out a one-page notice from reusable blocks and safely undo mistakes.

**Time:** about 20–30 hours

Before you start, you should know how to show a list from data, edit it with forms, save it in the browser, and read and write a JSON file (a text format for structured data).

## What to build

- The page is 600 units wide and 800 tall. Blocks stack from the top with no gaps: Heading is 80 high, Text 160, and Photo 240. Refuse a block that would not fit. Show the space used.
- Users add, edit, delete, duplicate and move blocks up or down. New blocks go last. Each gets the next ID, B1, B2 and so on. IDs are never reused, even after undo or delete.
- Heading text is 1–60 characters. Text is 0–500. A Photo holds a local image and a description. Reject invalid input and keep the old value.
- Each successful action is one undo step. A text edit counts once, when the user presses Enter or leaves the field. A new action after undo clears redo. Refused or unchanged actions add nothing.
- Save the page automatically. After a reload, blocks return and undo history starts empty.
- Export the whole page, photos included, to one file. Import replaces the page as one undo step. Reject a damaged or invalid file without changing anything.
- Support keyboard use. At 360 pixels wide, scale the page to fit. An empty page says “Empty page”.

## Sample page

Use a blank page, these texts, and one plain blue 600 by 240 pixel image made in any drawing program.

| Block | ID | Content | Height |
| :--- | ---: | ---: | ---: |
| Heading | B1 | Garden Day | 80 |
| Text | B2 | Meet at the gate at 10. | 160 |
| Photo | B3 | Blue image, “Garden gate” | 240 |

## Build and check

1. Add the three sample blocks. Their tops should be 0, 80 and 240, with 480 of 800 used. Reload and check the same result.
2. Move B3 up, giving B1, B3, B2 with tops 0, 80, 320. Change 10 to 11 in B2. Undo: text says 10. Undo: order is B1, B2, B3. Redo: B1, B3, B2. Add a Heading, B4, with text “Bring gloves”. Redo should be disabled.
3. Add a Text (720 used), then a Heading (800 used). Another Heading must be refused. Export. Delete all six blocks, then import. Expect B1, B3, B2, B4, B5, B6 with the same content. One undo returns the empty page. Redo restores all six.
4. Import a copy of the file with its last `}` removed. It should be rejected. Try an empty heading and 61 characters in B1. Both keep “Garden Day”. Using only the keyboard, move B4 up and undo it. Check the page at 360 pixels wide.

## Hints

- Keep blocks in one ordered list. Work out each top from the blocks above.
- Store enough about each action to reverse it, or keep copies of earlier pages.
- Check the whole imported file before replacing anything.

## Extra challenge

Save a group of blocks as a template that users can insert again.
