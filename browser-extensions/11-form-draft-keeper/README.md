# 11. Form Draft Keeper

Build an extension that saves half-filled forms and offers them back, while ignoring secrets. It helps anyone who has lost a long answer to a closed tab.

**Time:** about 14–18 hours

Before you start, you should know form controls, DOM events, `storage` and default versus current values.

## What to build

- Save changes within one second. A draft belongs to one form (`id`) at one address without its fragment; fields are known by `name`.
- Save text, email and textarea values, selects, checkboxes and radio buttons.
- Never save password, hidden or file inputs, fields whose `autocomplete` is `one-time-code` or starts `cc-`, or fields marked `data-no-draft`. A password stays excluded when shown as text.
- A form equal to its starting values has no draft.
- On return, each drafted form offers `Restore` and `Discard`. Nothing fills in by itself. While the offer is open, keep the old draft. Restore sends `input` and `change` events.
- Reset deletes the draft. So does a submit the page does not block. Then save nothing until the user types again.
- An options page sets draft lifetime in minutes (default 7 days) and can disable a site. Older drafts are deleted, not offered.
- Ask only for `storage`. The content script matches `http://localhost/*`.

## Sample page

`form.html`:

```html
<!doctype html><meta charset="utf-8">
<form id="job" method="dialog">
Name <input name="name"> Email <input name="email" type="email">
<textarea name="about"></textarea> <output>0</output>
<input type="radio" name="role" value="writer" checked>Writer
<input type="radio" name="role" value="editor">Editor
<input type="checkbox" name="day" value="mon">Mon
<input type="checkbox" name="day" value="tue">Tue
<input type="checkbox" name="day" value="wed">Wed
<select name="town"><option>Agra</option><option>Pune</option></select>
Password <input name="pw" type="password">
<button type="button" onclick="job.pw.type='text'">Show</button>
Card <input name="card" autocomplete="cc-number">
Code <input name="code" autocomplete="one-time-code">
Pet <input name="pet" data-no-draft>
<input type="hidden" name="token" value="t-99"> <input type="file" name="cv">
<button>Send</button> <button type="reset">Reset</button> <p></p>
</form>
<form id="note"><textarea name="about"></textarea></form>
<script>
job.about.oninput = () => job.querySelector("output").value = job.about.value.length;
job.onsubmit = e => { if (!job.email.value) { e.preventDefault(); job.querySelector("p").textContent = "Email needed"; } };
</script>
```

## Build and check

1. Enter name `Asha Rao`, about `I like` and `maps.` on two lines, Editor, Mon, Wed, Pune; press Show and enter password `pw-123`, card `0000111122223333`, code `246810`, pet `Bruno`. Close the tab, reopen: Restore returns the allowed values and shows count 12. Others are empty. Stored data contains none of the four secrets or `t-99`.
2. Type `Call me` in the second box. Press Send: blocked; reopen and both forms still offer drafts. Restore the first, add `asha@example.test`, Send and reopen: only the second form offers.
3. Discard it. Type `x` in Name and delete it: no offer after reopening. Type again, press Reset: no offer. A draft made at `?id=2` is not offered without that query, but is at `?id=2#top`.
4. Set lifetime 1 minute, make a draft, wait 2 minutes: no offer. Disable the site: typing creates no draft. Reload the extension: settings remain. Only `storage` is listed.

## Hints

- Your submit listener must run after the page has decided.
- Leaving a page may trigger one more save.
- Browsers may refill fields themselves; test by closing the tab.

## Extra challenge

Keep the last three versions of a draft and preview each.
