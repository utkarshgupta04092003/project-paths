# 23. Form Above the Keyboard

Build a lost-and-found report form where the keyboard never hides the field being typed in. It helps a desk volunteer file reports quickly on a small phone.

**Time:** about 7–11 hours

Before you start, you should know how to build scrolling screens, move focus between text fields (focus is the field receiving typing) and check simple input.

## What to build

- Stack seven field blocks with no gaps: Item 72 units high, Place 72, Date 72, Description 160, Finder 72, Phone 72, Notes 200.
- A 56-unit title bar stays at the top. A 64-unit Submit bar stays above the bottom space: the larger of the safe area (the strip kept clear by the system) and the keyboard height. The fields scroll between the bars.
- **Offset** is how far the fields have scrolled, from 0 to content height minus visible height (never below 0). On focus, scroll as little as possible to show the whole block. If it is taller than the visible area, put its top at the top. Keep the offset in range.
- **Next** moves to the next field. **Done** closes the keyboard. Opening it remembers the offset. Closing restores that offset, unless you scrolled by hand meanwhile; then keep the current one. Keep either in range.
- Item, Place and Date must not be blank. Date is a real `YYYY-MM-DD` date, not after today. Phone is empty or exactly 10 digits. Trim spaces first.
- **Submit** checks everything. Each invalid block grows by 24 for an error line, until the next Submit. Focus the first invalid field. If all is valid, save one report, close the keyboard, clear the form and set offset 0.
- A test screen sets screen size, safe area, keyboard height and today, and shows offset and visible height.

## Sample screens

| Case | Width × height | Safe area | Keyboard |
| :--- | ---: | ---: | ---: |
| Portrait | 360 × 800 | 34 | 336 |
| Landscape | 800 × 360 | 0 | 200 |

Set today to 2027-03-15.

## Build and check

1. Portrait, offset 0: visible height is 646 with the keyboard closed, 344 open. Tap Item, then press Next six times. Offsets are 0, 0, 0, 32, 104, 176, 376. Done: 0.
2. Tap Phone (176), scroll by hand to 50, press Done: 50. Tap Item (0), press Done: 50. Tap Phone, scroll to 300, Done: 74. Tap Place (72), Done: 74.
3. At offset 74, keyboard closed, with Item `Blue bag`, Place three spaces, Date `2027-03-16`, Finder `Sam`, Phone `12345`: press Submit. Place, Date and Phone show errors. Place is focused at offset 72. Next four times gives 72, 80, 152, 248. Done: 74. Correct them to `Gym`, `2027-03-15`, `9876543210` and Submit: one report, empty form, offset 0.
4. Landscape, empty form: visible height is 240, then 40. Tap Description: offset 216. Next: 376. Done: 0. Then check with the real keyboard on your emulator or simulator that the focused line and Submit stay visible.

If no keyboard appears, turn on the on-screen keyboard in the emulator or simulator settings. Platforms report keyboard space differently, so read your toolkit's guide to insets (reserved screen edges).

## Hints

- Write the scroll rule as a plain function of block top, block height, visible height and offset.
- Measure real block positions on screen. Large text changes them.

## Extra challenge

Keep the typing cursor visible inside a Notes field that grows as lines are added.
