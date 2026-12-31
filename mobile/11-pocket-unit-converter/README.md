# 11. Pocket Unit Converter

Build a phone app that converts lengths, weights and temperatures, and reads numbers the way the user writes them. It helps a traveller who sees `2.500` on a sign and must know whether that means two and a half or two thousand five hundred.

**Time:** about 8–12 hours

Before you start, you should know how to show text fields and pickers, save small settings, and do decimal arithmetic.

## What to build

- Convert length (mi, km, m, ft), weight (kg, lb) and temperature (°C, °F), only within one group. Use exactly 1 mi = 1609.344 m, 1 ft = 0.3048 m and 1 lb = 0.45359237 kg. °F = °C × 9/5 + 32.
- The user picks a number format: **English** (`1,234.5`), **French** (`1 234,5`, with a space) or **German** (`1.234,5`).
- Digits may be typed with no group mark. If marks are used, the first group has 1–3 digits and every later group exactly 3. A decimal part has 1–6 digits, with at least one digit before the decimal mark. Only temperatures may be negative. Trim outer spaces.
- Press **Convert** to get a result. Round to at most two decimals, halves away from zero. Drop trailing zeros, never show `-0`, and group thousands in the chosen format.
- Empty input shows nothing. Other invalid input, or a temperature below −273.15 °C (−459.67 °F), shows a message.
- Keep the last five successful conversions, newest first. The same number with the same two units moves to the top instead of repeating. Add **Clear history**.
- Format, units and history survive a restart. History is shown in the current format.

## Sample conversions

| Format | Typed | From → to | Expected |
| :--- | ---: | ---: | ---: |
| English | `1.25` | km → m | 1,250 m |
| English | `1,250` | m → km | 1.25 km |
| English | `26.2` | mi → km | 42.16 km |
| English | `6` | ft → m | 1.83 m |
| English | `1,005` | m → km | 1.01 km |
| English | `4.999` | m → km | 0 km |
| English | `150` | lb → kg | 68.04 kg |
| English | `5` | kg → lb | 11.02 lb |
| French | `1,25` | km → m | 1 250 m |
| French | `2 500` | m → km | 2,5 km |
| German | `2.500` | m → km | 2,5 km |
| English | `2.500` | m → km | 0 km |
| English | `-40` | °C → °F | -40 °F |
| English | `31.999` | °F → °C | 0 °C |

## Build and check

1. Do the eight English length and weight rows (rows 1–8). Each result matches.
2. Do the French and German rows and the second `2.500` row. In English, `1,25`, `12,50.0`, `.5` and `-3` km each show a message.
3. Check the two temperature rows, then 0 °C → 32 °F and 100 °C → 212 °F. `-459.67` °F gives `-273.15` °C. `-459.68` °F shows a message.
4. Clear history. In English, convert 1, 2, 3, 4 and 5 km to m, then 2 again, then 6, then try `1,25`. History holds 6, 2, 5, 4, 3, in that order. Force-close, reopen and choose French: the order is the same and the top line reads 6 km → 6 000 m.

## Hints

- Check the text against your format rules before turning it into a number.
- Ordinary floating-point numbers store 1.005 slightly too low. Look at decimal types or whole-number arithmetic.
- Save numbers in history, not formatted text.

## Extra challenge

Add a **Swap** button that exchanges the two units and converts the previous result without losing precision.
