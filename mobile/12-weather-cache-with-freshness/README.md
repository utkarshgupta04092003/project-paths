# 12. Weather Cache with Freshness

Provide a small forecast that remains useful when a phone loses its connection.

**Time:** about 8–12 hours

Before you start, you should know asynchronous results and storage.

## What to build

- Use a local fixture service and a controllable clock.
- Label forecasts stale after 30 minutes.
- Retain the last success on refresh failure.
- Distinguish first load offline from stale data.

## Sample fixture

Forecast A=18 °C at 09:00, B=21 °C at 09:40. Simulate a timeout at 09:31 and use a phone emulator or adapter.

## Build and check

1. Start offline with empty storage and show a retry action and no temperature.
2. Fetch A at 09:00; check 18 °C and a fresh label at 09:29.
3. At 09:31 the refresh times out: retain 18 °C and show stale.
4. Fetch B at 09:40 and restart: 21 °C is available as the last success.

## Hints

- Store the fetch timestamp with the data and test boundary values on a fake clock.

## Extra challenge

Prefetch another city while keeping separate timestamps.
