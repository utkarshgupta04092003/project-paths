# 13. Rhythm Window Game

Build a tap game using silent cues or an original metronome, with no sourced music.

**Time:** about 8–12 hours

Before you start, you should know elapsed time and UI events.

## What to build

- Judge each cue once against a monotonic clock.
- Perfect means within 40 ms inclusive, good within 100 ms inclusive.
- Miss when a cue expires.
- Ignore taps outside any unjudged window.

## Sample fixture

Cues at 1000,1600,2200,2800 ms. Test taps at 1040,1500 and 2050. Advance the clock to 3000 ms.

## Build and check

1. Judge 1040 as perfect for cue 1.
2. Judge 1500 as good for cue 2.
3. Ignore the 2050 tap; cue 3 is still pending at that time.
4. At 3000 display one perfect, one good and two misses.

## Hints

- Test the judgment function with a fake clock independent of rendering.

## Extra challenge

Add a player-calibrated offset to timestamps.
