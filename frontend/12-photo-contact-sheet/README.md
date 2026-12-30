# 12. Photo Contact Sheet

Build a page that helps a club secretary turn local photos into neat, captioned sheets ready to print.

**Time:** about 9–13 hours

Before you start, you should know how to read files the user picks, lay out a grid, and change styles for printing.

## What to build

- Let users choose several image files. Add each batch at the end, sorted by file name. Skip a file with the same name and size as one already added, and say so.
- Put four photos on each A4 portrait page, in two columns and two rows. Use 10 mm page margins and 5 mm gaps. Show “Page 1 of 3” style labels on screen, and “No photos yet” when empty.
- Fit each whole photo inside its box without stretching or cropping.
- Start each caption as the file name without its ending. Allow up to 60 characters, including none, and wrap long text.
- Let users remove a photo. Later photos move up to fill the space.
- For a file that cannot be read as an image, name it in an error and keep the others.
- Save edited captions by file name and size. Photos need not survive a reload, but choosing one again restores its caption.
- Printing should show only the sheets. Controls must work with a keyboard, and the screen preview must fit 360 pixels wide.

## Sample photos

In a drawing program, make ten images named `photo-01.png` to `photo-10.png`. Make odd numbers 1200 by 800 pixels and even numbers 800 by 1200. On each, draw a large circle and its number. Also save any plain text as `broken.jpg`.

## Build and check

1. Choose all ten photos. Expect three pages holding 4, 4, and 2. Page 1 holds photos 01 to 04, and page 3 holds 09 and 10. Every circle should stay round.
2. Change the caption of photo 02 to `Blue kettle on a shelf`. Type 61 characters into another caption; only 60 should remain. Open print preview at 100% scale with browser headers off. Expect three pages and no controls.
3. Choose `broken.jpg` and `photo-03.png` together. The page should name the unreadable file, say photo 03 is already added, and still show ten photos.
4. Using only the keyboard, remove photo 01. Expect pages of 4, 4, and 1, with photos 02 to 05 first. Remove photo 10, leaving two full pages. Reload and check for “No photos yet”. Choose `photo-02.png`; its caption should return. Check the page at 360 pixels wide.

## Hints

- Split the photo list into groups of four before drawing pages.
- Check print preview early. Print sizes and screen sizes behave differently.
- A box that fills the page exactly can spill onto an extra page.

## Extra challenge

Let users choose between A4 and Letter paper.
