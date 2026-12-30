# 15. Accessible Transit Companion

Build a fixture transit arrivals screen usable with a screen reader and large system text.

**Time:** about 10–15 hours

Before you start, you should know basic native list layouts.

## What to build

- Put focus in logical order.
- Announce updated arrivals once per refresh.
- Convey status in text as well as colour.
- Avoid truncating essential text at 200% system font scaling or the closest supported setting.

## Sample fixture

Stops Oak and Pine. Oak initially has B2 in 7 minutes and C1 delayed 12 minutes; a refresh changes B2 to 5 minutes. Use manual accessibility navigation plus any toolkit test inspection.

## Build and check

1. At normal size follow focus from stop selector to arrivals, then refresh.
2. With the screen reader, confirm C1 includes the delayed status and minutes.
3. At large text, check both routes, numbers and status remain readable on a small emulator.
4. Refresh and hear one update announcement containing the new B2 value.

## Hints

- Use semantic native elements and check behavior with system settings.

## Extra challenge

Add an alternate view optimized for switch navigation.
