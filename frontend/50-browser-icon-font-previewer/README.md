# 50. Browser Icon Font Previewer

Build a previewer that helps a designer open an icon font from their computer and check its glyphs (drawn shapes), sizes, and spacing.

**Time:** about 16–22 hours

Before you start, you should know how to read a chosen file as bytes, apply a font to page text, and understand code points (numbers that identify characters).

## What to build

- Open local TTF and OTF font files without uploading them. List every mapped code point in ascending order with its glyph. Show “No glyphs” for a font that maps none.
- Select the first glyph after opening. Show the selected code point, its advance width (space it takes in a line) in font units and pixels, and the font's units per em (units matching the text size).
- Accept a whole size from 16 to 256 pixels, starting at 64. Reject other values and keep the old size.
- Preview two strings: the selected glyph three times, and the selected glyph between two copies of U+E001. Show each string's width, calculated from advance widths, with no extra spacing. Show pixel values to at most one decimal place.
- Let users look up a hexadecimal code, such as `E002` or `u+e002`. An unmapped code says “Not in this font” without showing a substitute. Invalid input gets a message. Neither changes the selection.
- A broken file shows an error and keeps the previous font. Remember size across reloads, but ask for the file again. Support keyboard use and fit 360 pixels wide.

## Sample fonts

Use a free font editor to make fonts with 1000 units per em, no kerning (pair spacing), and only these mapped codes. Remove any others the editor adds.

| File | Code | Shape | Advance width |
| :--- | ---: | ---: | ---: |
| `icons.ttf` | U+E001 | square | 1000 |
| `icons.ttf` | U+E002 | triangle | 600 |
| `icons.ttf` | U+E003 | narrow bar | 300 |
| `icons-b.ttf` | U+E001 | circle | 500 |

Also rename a plain text file to `broken.ttf`.

## Build and check

1. Open `icons.ttf`. Expect U+E001, E002, and E003, with E001 selected.
2. Using only the keyboard, select E002 and set size 100. Expect 600 units, 60 pixels, and string widths 180 and 260. At size 64 expect 38.4 pixels and widths 115.2 and 166.4.
3. Look up E004: “Not in this font”. Enter `xyz` and size 257; both are rejected. Open `broken.ttf`. The three glyphs, E002 selection, and size 64 should remain.
4. Open `icons-b.ttf`. Expect one circle, E001 selected, 500 units, 32 pixels, and both widths 96. Reload and reopen it; size stays 64. Check at 360 pixels wide.

## Hints

- A font-reading tool can tell you which codes are mapped and their widths.
- Browsers silently borrow missing characters from other fonts. Decide what exists from the font's own map.
- Finish reading a new font before replacing the old one.

## Extra challenge

Let users pick several glyphs and print a reference sheet with their codes.
