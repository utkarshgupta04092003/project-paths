# 11. Pocket Unit Converter

Build an accessible native unit converter that remembers the user's units.

**Time:** about 5–8 hours

Before you start, you should know simple forms and decimals.

## What to build

- Support kilometres/metres and Celsius/Fahrenheit.
- Parse numbers using the selected locale.
- Round display to at most two decimals.
- Retain unit preferences after restart.

## Sample fixture

Use English with decimal point and French with decimal comma. Fixture values are 1.25 km, 0 °C and -40 °C.

## Build and check

1. In English convert 1.25 km to 1250 m.
2. Switch to French and type 1,25 km: show the same value using locale-formatted text.
3. Check 0 °C returns 32 °F and -40 °C returns -40 °F.
4. Restart with temperature units chosen and verify they restore. Try empty input: no result appears.

## Hints

- Convert before applying display formatting.

## Extra challenge

Let users swap input and output units without rounding stored values.
