# 27. Interactive Color Palette Studio

Build a palette tool that helps a designer check whether text will be readable and export the chosen colors.

**Time:** about 9–13 hours

Before you start, you should know how to build form controls, apply a chosen color to text, use a formula in code, and save data in the browser.

## What to build

- Let users add, edit, and delete named colors. Names use 1 to 20 letters, digits, or hyphens, and are unique ignoring case. Accept `#RGB` or `#RRGGBB`, and show six uppercase digits. Reject anything else and keep the old values.
- Let users choose text and background colors. Preview normal and large text and show the contrast ratio (how different their brightness is) to two decimals.
- Label the unrounded ratio: 7 or more “AAA”, 4.5 or more “AA”, 3 or more “Large text only”, otherwise “Fail”.
- Save chosen pairs. Reject a repeated pair; swapping text and background makes a different one. Refuse to delete a color used by a saved pair.
- Export text with one `color name hex` line per color, then one `pair text background ratio label` line per pair, each group in the order added.
- Save colors and pairs across reloads. Support keyboard use and a width of 360 pixels without sideways scrolling.

## Contrast formula

Divide each red, green, and blue value (0–255) by 255. Call the result c. If c is at most 0.04045, use c ÷ 12.92. Otherwise use ((c + 0.055) ÷ 1.055) to the power 2.4.

Brightness is 0.2126 × red + 0.7152 × green + 0.0722 × blue. The ratio is (lighter + 0.05) ÷ (darker + 0.05).

## Sample colors

| Name | Value |
| :--- | ---: |
| ink | `#000000` |
| paper | `#FFFFFF` |
| mist | `#CCCCCC` |
| slate | `#777777` |

## Build and check

1. On paper, ink should show 21.00 AAA, mist 1.61 Fail, and slate 4.48 Large text only. Paper text on slate should also show 4.48.
2. Change slate to `#767676` and expect 4.54 AA on paper. Add sky as `#00F`: it should show `#0000FF` and 8.59 AAA. Add red as `#f00` and expect 4.00 Large text only. Change mist to `#595959` for 7.00 AAA.
3. Try `#12G456`, `123456`, and `#12345` as ink's value, then add a color named `Ink`. All should be rejected. Save ink on paper, then slate on paper. Try saving the first again and deleting slate. Both should be refused.
4. Reload and export. Expect color lines for ink, paper, mist, slate, sky, red, then `pair ink paper 21.00 AAA` and `pair slate paper 4.54 AA`. Using only the keyboard, delete the slate pair, then slate. View at 360 pixels wide.

## Hints

- Keep calculation apart from display, so you can check it with black and white first.
- Pairs should refer to colors, so an edit updates them.

## Extra challenge

For a failing pair, suggest a darker or lighter text color that reaches 4.5.
