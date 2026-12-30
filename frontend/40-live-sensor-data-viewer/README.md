# 40. Live Sensor Data Viewer

Before you start, you should know how to manage updates on a web page and save data in the browser.

## What to build

Handle a simulated data stream with gaps and fast bursts of updates.

## Sample setup

Send one sample reading per second, skip second 5, then send a burst of 100 readings.

## Build and check

1. Display readings as they arrive and leave a gap for the missing second.
2. Play the burst and check that the newest reading appears without locking the controls.
3. Pause the view. Keep collecting data and catch up when the user resumes.

## Hints

- Keep a fixed window of recent samples and update the chart in batches.

## Extra challenge

Add a download of the readings shown in the current range.
