# 24. Share Sheet Clipper

Build an app that receives text shared from other apps and keeps it as clips. It helps someone collect links and notes without copying and pasting.

**Time:** about 8–12 hours

Before you start, you should know how to show lists, save records and add platform settings to your project. The share sheet is the system menu of places to send things. Receiving from it needs an intent filter on Android or a share extension (a small add-on app) on iOS. Some cross-platform toolkits need native code for this.

## What to build

- Your app appears in the share sheet for plain text, and works whether or not it was already running.
- A share opens a preview with **Save** and **Cancel**. Nothing is stored before Save. On iOS the preview may live in the share extension.
- Trim spaces and line breaks at both ends. Empty text shows **Nothing to save**. Over 500 characters shows **Too long**. Neither can be saved.
- The link of a clip is the first `http://` or `https://` part, up to a space, line break or the end. Otherwise it has none.
- Text exactly equal to a saved clip (capitals matter) shows **Already saved**. Save adds no copy: it raises that clip's share count and moves it to the top.
- The list shows newest saved or re-shared first, with link and share count. It survives restarts.
- One share gives one preview. Rotating or reopening from recent apps must not bring back a handled share. A test box feeds text through the same code as real shares.

## Sample shares

In order. Quote marks are not part of the text; `\n` means a line break.

| No. | Text | Press |
| :--- | :--- | ---: |
| 1 | `"Buy rice"` | Save |
| 2 | `"  Buy rice  "` | Save |
| 3 | `"buy rice"` | Save |
| 4 | `"    "` | none |
| 5 | `"Train: https://transit.example.test/r?line=4 check"` | Save |
| 6 | `"https://a.example.test"` | Cancel |
| 7 | `"https://a.example.test"` | Save |
| 8 | the letter `x` 500 times | Save |
| 9 | the letter `x` 501 times | none |
| 10 | `"Line one\nLine two"` | Save |
| 11 | `"Map http://b.example.test and https://c.example.test"` | Save |
| 12 | `"ftp://files.example.test"` | Save |
| 13 | `"Buy rice"` | Save |

## Build and check

1. With the test box, feed 1–4. Share 2 says Already saved. There are two clips, `buy rice` above `Buy rice`; the lower has count 2. Share 4 says Nothing to save.
2. Feed 5–7. Share 7 is not "Already saved". There are four clips. The link from share 5 is `https://transit.example.test/r?line=4`.
3. Feed 8–12. Share 9 says Too long. There are eight clips. Shares 8, 10 and 12 have no link. Share 11's link is `http://b.example.test`. Share 10 keeps two lines.
4. Send share 13 through the real share sheet only, not the test box. Force-close your app, select the text `Buy rice` in another app, share it and Save. Some browsers add a link to shared text; remove it or use another app. It moves to the top with count 3; still eight clips. Rotate and reopen from recent apps: no new preview. Restart: the list is the same.

## Hints

- Turn every source into the same plain input: one piece of text.
- An iOS extension runs separately from your app. Read how the two can share storage (app groups).

## Extra challenge

Accept a shared image and keep a small preview of it.
