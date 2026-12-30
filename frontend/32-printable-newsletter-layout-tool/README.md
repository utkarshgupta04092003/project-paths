# 32. Printable Newsletter Layout Tool

Build a layout tool that helps a volunteer turn short stories and photos into a newsletter that prints as previewed.

**Time:** about 14–20 hours

Before you start, you should know how to lay out columns, change page content from a form, save data in the browser, and use your browser's print preview.

## What to build

- Show stories in two columns on paper-shaped pages, filling left, right, then the next page.
- Offer A4 (210 by 297 mm, the starting choice) and Letter (216 by 279 mm) paper, with 15 mm margins and 6 mm between columns. Use 11-point body text.
- Let users edit headlines, story text and captions, and reorder stories with “Move up” and “Move down” buttons. Reject a blank headline and keep the old one. An empty story shows only its headline and any photo.
- Continue long stories onto new pages without losing or repeating text. Label each page “Page N of M”.
- Never split a photo from its caption. Never leave a headline at the bottom of a column without at least two lines of its story, if it has any.
- Print only the newsletter pages, not the editing controls.
- Save stories, order and paper size. “Reset” restores the sample. Support keyboard use. At 360 pixels wide, shrink the preview to fit.

## Sample stories

Make two 1200 by 800 pixel pictures: a bench and a row of seedlings.

| Order | Headline | Story | Photo and caption |
| ---: | :--- | :--- | :--- |
| 1 | Bench Repairs Done | The two benches by the pond have new seats. Thank Mira Sol and her team. | Bench: “Ready for visitors.” |
| 2 | Seedling Swap | Bring spare seedlings on Saturday morning. Label each pot with its name. | Seedlings: “Tomatoes and basil.” |
| 3 | Quiet Hour | The reading room will be quiet from two to three each Friday. | None |

For the long test, add 40 paragraphs to story 2. Paragraph N starts `Paragraph N.` and then repeats this sentence five times: `The library garden needs more volunteers to water the beds.`

## Build and check

1. Show the sample on A4 in two columns. It should fit on “Page 1 of 1”, with each photo above its own caption. Switch to Letter and check the same.
2. Using only the keyboard, move story 3 up twice. The order should be Quiet Hour, Bench Repairs Done, Seedling Swap. Try a blank headline on Quiet Hour. The old headline should remain.
3. Add the 40 paragraphs. Expect at least 2 pages, with correct page labels. Read across each column break. Paragraphs 1 to 40 should appear once each, in order, with no clipped (cut off) line.
4. Choose A4 and reload; order and long story should remain. Save as PDF at 100% scale, without browser headers and footers. Page count and each page's first and last words should match the preview. Check the preview at 360 pixels wide, then reset and check for one page.

## Hints

- Lay out pages at real size, then scale the preview.
- To find where a page is full, measure the content after adding each piece.
## Extra challenge

Offer a one-column layout without duplicating the stories.
