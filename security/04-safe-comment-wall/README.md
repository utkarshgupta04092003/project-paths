# 04. Safe Comment Wall

Build a comment wall that wrongly runs visitors' text as code, then make it safe. It helps site owners accept messages without putting readers at risk.

**Time:** about 8–12 hours

Before you start, you should know HTML forms, how a server builds a page and saves data, and how to open the browser console.

Run this only on your computer and test only your own app. The test scripts just show the word `BOO`.

## What to build

- `GET /` shows a form and all comments, newest first. Each has a name, message and optional website link.
- `POST /comments` trims all three fields. Name needs 1–30 characters and message 1–200. Success returns `303` back to `/`; invalid input returns `400` and saves nothing.
- The fixed page displays every field as text, using output encoding (turning characters such as `<` into harmless codes).
- A website must be empty or start with `http://` or `https://`, ignoring case. Otherwise return `400`. An already saved bad link appears as plain text.
- Send `Content-Security-Policy: default-src 'self'`, a browser rule that blocks inline scripts.
- Comments survive restart. The form works by keyboard and fits 360 pixels.

## Sample comments and weak code

| Name, in posting order | Message | Website |
| :--- | :--- | ---: |
| Mira | Loved the plant swap. | |
| Dev | 5 < 7 & "seven" > five | https://example.com/dev |
| Noor | `<script>alert('BOO')</script>` | |
| Ana | `<img src="x" onerror="alert('BOO')">` | |
| Sam | Visit my page | javascript:alert('BOO') |

```text
for each comment, newest first:
  page = page + "<p><b>" + name + "</b> " + message + "</p>"
  if website != "": page = page + "<a href='" + quoted_website + "'>site</a>"
where quoted_website = website with each ' replaced by &#39;
```

## Build and check

1. Build the weak page without the security header. Post all five. Loading `/` shows two `BOO` boxes. Clicking Sam's link shows another.
2. Add output encoding without changing saved data. Loading shows no boxes, and all messages look as typed. Sam's link still runs: encoding is not enough for links.
3. Add the link rule. Sam now has no clickable link. Posting `JavaScript:alert('BOO')` as a website gets `400`. A blank message and 201 letters also get `400`. Exactly 200 letters succeeds, making six comments.
4. Add the header. In a test only, switch encoding off and reload: no box appears, and the console reports blocked code. Switch it back on. Restart and see six comments. Post from a second browser session, then reload the first: seven.

## Hints

- Prefer your template tool's automatic encoding. If encoding by hand, handle `&` first and include both quote marks.
- Encode when showing data, and keep CSS and scripts in separate files.

## Extra challenge

Allow `**bold**` without allowing any other markup.
