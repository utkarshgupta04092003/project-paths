# 16. Accessibility Spot Checker

Build an extension that finds common accessibility mistakes (things that stop some people using a page). It helps web students fix their pages early.

**Time:** about 10–14 hours

Before you start, you should know HTML forms, CSS colours and the DOM.

## What to build

A popup button checks the current page and lists rule, tag and text or source, plus a total. Clicking a row highlights the element. Skip `display:none`, `visibility:hidden` and `aria-hidden="true"` content. Permissions: only `activeTab` and `scripting`.

A name is non-blank text. Controls are `select`, `textarea` and inputs except hidden, submit, button, reset and image.

- `page-lang`: `html` has no non-blank `lang`.
- `heading-order`: the first heading is not `h1`, or a level rises by more than one.
- `img-alt`: an image lacks the `alt` attribute (`alt=""` is fine).
- `control-name`: a control lacks a named `label`, `aria-label` or `aria-labelledby` target. Placeholders do not count.
- `empty-name`: a button or link has no text, `aria-label`, `aria-labelledby` text or named image.
- `duplicate-id`: report each later use.
- `contrast`: check elements with their own text, except `option`, against the nearest non-transparent background, else white. Use the WCAG (web accessibility standard) contrast ratio. Require 4.5, or 3 for large text: at least 24px, or bold and at least 18.66px.

## Sample page

```html
<!doctype html><meta charset="utf-8">
<h2>Sign-up</h2><h3>Details</h3><h1>Welcome</h1><h3>Fees</h3>
<img src="logo.png"><img src="line.png" alt="">
<label for="name">Name</label><input id="name">
<label>Email <input type="email"></label>
<input placeholder="Phone">
<label for="city"> </label><select id="city"><option>Pune</option></select>
<textarea aria-labelledby="note"></textarea><span id="note">Notes</span>
<input aria-label="  "><input type="hidden">
<button></button><button aria-label="Close">×</button>
<a href="/help"><img src="q.png" alt="Help"></a>
<a href="/more"><img src="m.png" alt=""></a>
<p style="color:#767676">A</p>
<p style="color:#777777">B</p>
<div style="background:#777777"><p style="color:#fff">W</p></div>
<p style="color:#949494;font-size:24px">C</p>
<p style="color:#949494;font-size:23px">D</p>
<p style="color:#949494;font-size:19px;font-weight:bold">E</p>
<p style="color:#969696;font-size:30px">F</p>
<p style="color:#777777" hidden>Old</p>
<div aria-hidden="true"><button></button></div>
<p id="name">Again</p>
```

## Build and check

1. `page-lang` 1. `heading-order` 2: Sign-up and Fees. `duplicate-id` 1: Again.
2. `img-alt` 1: logo. `control-name` 3: Phone, the city select and the blank-label input. `empty-name` 2: the empty button and the `/more` link.
3. `contrast` 4: B (4.48), W (4.48), D (3.03) and F (2.96). A, C and E pass.
4. The total is 14, and stays 14 after highlighting and checking again. Add `<html lang="en">` after the first line and `alt="Logo"` to the logo: total 12. The manifest has exactly the two permissions.

## Hints

- Compare unrounded ratios. Round only for display.
- The computed style (final CSS values) gives colour, size and weight.

## Extra challenge

Export the report as a text file with a suggested fix for each row.
