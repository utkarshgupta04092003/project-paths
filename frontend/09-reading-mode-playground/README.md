# 09. Reading Mode Playground

Build an article page that helps readers change how text looks until it is comfortable to read.

**Time:** about 6–9 hours

Before you start, you should know how to change styles in response to a control and save settings in the browser.

## What to build

- Offer the four settings below. Give each control a visible label and show its current value. Show line spacing with one decimal place.
- Stop at the smallest and largest values. Disable a button that cannot go further.
- Apply changes to the article at once. Page width is a maximum, so the article must still fit smaller screens.
- Save settings across reloads. If one saved value is missing or invalid, use its starting value and keep the others.
- Add a Reset button that restores and saves every starting value.
- Make all controls work with a keyboard. At 360 pixels wide, even the largest text must need no sideways scrolling.

## Sample settings

| Setting | Start | Smallest | Largest | Step |
| :--- | ---: | ---: | ---: | ---: |
| Text size (pixels) | 18 | 14 | 32 | 2 |
| Line spacing (times text size) | 1.5 | 1.2 | 2.2 | 0.1 |
| Page width (pixels) | 640 | 320 | 960 | 80 |

The fourth setting is contrast (how strongly text stands out). Start with Light.

| Theme | Text | Background | Link |
| :--- | ---: | ---: | ---: |
| Light | `#222222` | `#FFFFFF` | `#0B57D0` |
| Dark | `#EEEEEE` | `#121212` | `#8AB4F8` |
| High contrast | `#FFFF00` | `#000000` | `#00FFFF` |

## Sample article

Use this content. Add more paragraphs until it needs scrolling. Make your own 1200 by 800 pixel picture of a plant.

> **Growing Herbs on a Balcony** (main heading)
>
> **Start small** (subheading)
>
> Pick two herbs you already cook with. Mint and coriander are good choices.
>
> Read the full guide: `https://example.com/guides/balcony-gardens/watering-schedule-for-very-hot-weeks` (a link showing its whole address)
>
> (picture) Caption: Mint in a clay pot.

## Build and check

1. Show the article and controls. Check for 18, 1.5, 640, and Light.
2. Using only the keyboard, press text size up seven times and line spacing up seven times. They should show 32 and 2.2, with both up buttons disabled. Press width down four times. It should show 320, with its down button disabled.
3. Reset. Press text size up three times, choose Dark, and reload. Check for 24 and Dark. Change the saved text size to 500 with the browser's developer tools and reload. It should show 18, still in Dark.
4. Choose High contrast and text size 32 at 360 pixels wide. The link and picture should fit without sideways scrolling. Reset, reload, and check for all four starting values.

## Hints

- Keep the settings in one place and let the styles read from it.
- Long web addresses need permission to break onto a new line.

## Extra challenge

Offer two saved reading profiles, such as “Day” and “Night”.
