# 22. Document Review Viewer

Build a viewer that helps a committee read a long notice, mark passages, and jump between comments.

**Time:** about 10–14 hours

Before you start, you should know how to find text inside a string, wrap part of a paragraph in a highlight, and save data in the browser.

## What to build

- Show ten numbered paragraphs and a comment list. Highlight each commented passage.
- Add a comment by choosing a paragraph, typing exact words from it, and writing a note. Letter case matters. Reject a blank note, words missing or repeated in that paragraph, and words overlapping a highlight.
- List comments by paragraph, then by position within it.
- Choosing a comment, or pressing Next or Previous, scrolls to its passage and marks it current with more than color. Disable a button that cannot go further. At first, Next picks the first comment.
- Switch between original and revised documents. If a comment's words no longer appear exactly once in its paragraph, list it under “Needs review” without a highlight. Next and Previous skip it.
- Let users delete comments. Save them across reloads. With none, show “No comments yet”.
- Support keyboard use and a width of 360 pixels without sideways scrolling.

## Sample document

Paragraphs 2, 5, and 9:

- **P2:** `Opening hours will change in May. The reading room will open at nine and close at six.`
- **P5:** `Volunteers will sort returned books each Friday. New volunteers will train on the first Friday.`
- **P9:** `The annual book sale moves to the east hall. All prices stay the same as last year.`

For each other number N, repeat `Section N has no proposed changes.` eight times.

The revised version removes P9 (other numbers stay the same) and changes two paragraphs:

- **P2:** `Opening hours will change in May. The reading room will open at nine and close at five.`
- **P5:** `From June, volunteers will sort returned books each Friday. New volunteers will train on the first Friday.`

Load these comments on the first visit only:

| ID | Paragraph | Words | Note |
| :--- | ---: | ---: | ---: |
| C1 | 9 | moves to the east hall | Is the hall booked? |
| C2 | 2 | close at six | Staff leave at five. |
| C3 | 5 | each Friday | What time? |

## Build and check

1. Show the original. The list should read C2, C3, C1. Using only the keyboard, press Next three times. You should reach P9, with Next disabled.
2. Try `Friday` and `friday` on P5, then `at six` on P2. All three should be rejected. Add `first Friday` to P5 as C4 with the note `Check the date.` The order should be C2, C3, C4, C1.
3. Reload, then switch to the revised version. C3 and C4 should stay highlighted. C2 and C1 should need review, and P10 should have no highlight. Switch back and check for all four highlights.
4. At 360 pixels wide, choose C1 and check that its passage comes into view. Delete all four comments and reload. Check for “No comments yet”.

## Hints

- Save the paragraph number and the words, not screen positions.
- Work out highlights again whenever the document version changes.

## Extra challenge

Let users mark comments as resolved and filter the list by open or resolved.
