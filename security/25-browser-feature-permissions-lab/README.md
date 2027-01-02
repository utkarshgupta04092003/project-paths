# 25. Browser Feature Permissions Lab

Build local pages that control which page and embedded frame may even ask for the camera or microphone. It helps site owners limit what third-party content can reach.

**Time:** about 8–12 hours

Before you start, you should know HTML, basic JavaScript, HTTP response headers, and that an origin is scheme, host and port together.

Use Chrome or another Chromium browser: at the time of writing, Firefox and Safari do not support the `Permissions-Policy` header.

## What to build

- Serve an app on `http://127.0.0.1:8300`, and widgets on ports 8301 and 8302.
- `Permissions-Policy` (a header listing who may use a browser feature) on the app is `camera=(), microphone=()` for every page unless listed here:
  - `/capture`: `camera=(self), microphone=()`
  - `/meet`: `camera=(self "http://127.0.0.1:8301"), microphone=(self)`
- The app's `/probe` frame page sends no policy header. The widget page `/widget` sends none; `/locked` sends `camera=(), microphone=()`.
- Each page and frame (`iframe`) reports `document.featurePolicy.allowsFeature(name)` for both features. Frames send results to the parent with `postMessage`; the parent accepts only expected origins and frames.
- The page shows a results table. A button on each app page tries `getUserMedia` for the camera only, shows the error name or a preview, then stops every track. Nothing is recorded or sent.
- A check command reads the headers of `/report`, `/capture`, `/meet` and an unknown path, and compares them with your policy list.

## Sample frames

"Allow" is the frame's `allow` attribute, which passes a feature to a frame.

| # | Page and frame | Allow |
| :--- | :--- | ---: |
| 1 | `/report` itself | |
| 2 | `/report`, app `/probe` | |
| 3 | `/report`, 8301 `/widget` | `camera; microphone` |
| 4 | `/capture` itself | |
| 5 | `/capture`, app `/probe` | |
| 6 | `/capture`, 8301 `/widget` | `camera` |
| 7 | `/meet` itself | |
| 8 | `/meet`, app `/probe` | |
| 9 | `/meet`, app `/probe` | `camera 'none'` |
| 10 | `/meet`, 8301 `/widget` | |
| 11 | `/meet`, 8301 `/widget` | `camera; microphone` |
| 12 | `/meet`, 8301 `/locked` | `camera; microphone` |
| 13 | `/meet`, `localhost:8301/widget` | `camera; microphone` |
| 14 | `/meet`, 8302 `/widget` | `camera; microphone` |
| 15 | `/missing` (404) itself | |

Widget addresses use `127.0.0.1` except row 13.

## Build and check

1. Build the pages with no policy on app pages. Rows 1–5, 7, 8, 11, 13, 14 and 15 report both features `true`. Row 6 is camera only, 9 is microphone only, and 10 and 12 are neither.
2. Add the headers. Rows 1–3 and 15 are now `false` for both. Rows 4 and 5 allow only camera. Row 6 allows neither.
3. Check `/meet`. Rows 7 and 8 allow both, 9 only microphone, 11 only camera, and 10, 12, 13 and 14 neither. Developer tools (Application, Frames) agree.
4. Run the check command: it passes. Change `/capture` to `camera=*`: it fails and names that page. Restore it. The button on `/report` gives `NotAllowedError` without a prompt. On `/capture`, allow access: a preview appears. Without a camera, start a separate Chrome test profile with `--use-fake-device-for-media-stream`.

## Hints

- "Allowed by policy" is not the same as "the user said yes".
- A frame is limited by its parent and by its own header.

## Extra challenge

Add a report-only policy for one more feature and show the reports the browser sends.
