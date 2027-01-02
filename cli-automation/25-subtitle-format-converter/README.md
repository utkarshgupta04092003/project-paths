# 25. Subtitle Format Converter

Build a tool that converts subtitle files between SRT and WebVTT (two text formats for captions) and fixes their timing. It helps people who add captions to videos.

**Time:** about 6–9 hours

Before you start, you should know string splitting, time arithmetic in milliseconds, and sorting.

## What to build

- `subs IN OUT [--shift MS]` picks formats from the `.srt` or `.vtt` endings. Accept LF or CRLF; write UTF-8 with LF.
- A cue (one caption) is a block ended by a blank line: an optional number or name line, a timing line, then text. SRT times look like `00:00:01,250`. WebVTT uses a dot, may omit hours, and may have settings after the end time; drop them. Skip WebVTT `NOTE` blocks.
- WebVTT output starts `WEBVTT`, with no cue numbers. SRT output numbers cues from 1. Separate blocks by one blank line. Both write hours.
- Remove `<font ...>` and `</font>` tags. Keep `<i>`, `<b>`, `<u>` and their closing tags. Elsewhere, WebVTT writes `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;`; reading it turns them back.
- A cue with no text left is dropped: `empty cue at line N` (its timing line).
- `--shift` adds milliseconds to both times. Drop a cue ending at or before zero; raise a negative start to zero.
- Sort by start time; equal starts keep file order. Report `overlap at TIME` (the cue's start, with a dot) when a cue starts before the latest end of any earlier cue.
- A bad time, minutes or seconds above 59, or an end not after the start gives `line N: REASON` for the timing line. Write no file. Exit with 1; bad usage or an existing `OUT` exits with 2; else 0.

## Sample file

Save as `talk.srt`.

```text
1
00:00:01,250 --> 00:00:02,000
Hello, and welcome.

2
00:00:03,000 --> 00:00:04,500
Fish & chips < 5 pounds

3
00:00:04,500 --> 00:00:06,000
<i>Back to back</i>

4
00:00:08,000 --> 00:00:11,000
<font color="red">Long line</font>
second line

5
00:00:09,000 --> 00:00:10,000
(door slams)

6
00:00:10,500 --> 00:00:12,000
Who is there?

7
00:00:20,000 --> 00:00:21,000
Nearly done

8
00:00:15,000 --> 00:00:16,000
Out of order

9
00:00:15,000 --> 00:00:15,900
Same start

10
00:59:59,500 --> 01:00:00,250
Over the hour

11
01:00:01,000 --> 01:00:02,000
<font size="3"></font>
```

## Build and check

1. Convert to WebVTT: 10 cues, `empty cue at line 43`, and the second cue's text is `Fish &amp; chips &lt; 5 pounds`.
2. "Out of order" and "Same start" come before "Nearly done". Overlaps are at `00:00:09.000`, `00:00:10.500` and `00:00:15.000`.
3. With `--shift -4000` there are 9 cues. The first is `00:00:00.000 --> 00:00:00.500`, the last `00:59:55.500 --> 00:59:56.250`. With `--shift -2000` the first starts at `00:00:01.000`.
4. Convert step 1's file back to SRT: `Fish & chips < 5 pounds` returns, and no `font` tag does. Then save as `extra.vtt`:

   ```text
   WEBVTT

   NOTE made by hand
   second note line

   intro
   00:01.000 --> 00:02.000 line:0 align:start
   Tom &amp; Jo

   00:00:05.000 --> 00:00:05.000
   Bad
   ```

   It fails with `line 10: end not after start`. Delete the last cue: SRT shows `00:00:01,000 --> 00:00:02,000` and `Tom & Jo`.

## Hints

- Store each time as one number of milliseconds.
- Parse both formats into the same list of cues.

## Extra challenge

Add `--scale` to fix captions that drift further the longer the video runs.
