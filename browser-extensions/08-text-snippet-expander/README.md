# 08. Text Snippet Expander

Build an extension that turns short codes typed into a page into longer text. It helps people who write the same replies often.

**Time:** about 12–16 hours

Before you start, you should know keyboard and input events, the text cursor and selection, and `storage`.

## What to build

- An options page saves shortcuts and texts. A shortcut is `;` followed by 1–19 letters or digits. Reject repeats (case matters). Text has 1–500 characters, may contain line breaks, and may hold one cursor mark `{|}`.
- Pressing Space expands when the text from the last space or line start to the cursor is exactly a shortcut. The Space is not typed.
- Put the cursor at `{|}`, or else after the text.
- Backspace as the very next key restores the shortcut and space.
- Work in `textarea`, text and search inputs and editable boxes. Never in password or other inputs, or with selected text.
- In a single-line input, line breaks become spaces. If the result exceeds `maxlength`, do not expand.
- The page must receive an `input` event.
- Ask only for `storage`. The content script matches `http://localhost/*`.

## Sample data

| Shortcut | Text |
| :--- | ---: |
| `;hi` | `Hello {\|}, thank you.` |
| `;sig` | `Regards,` then a line break and `Mira Rao` |
| `;addr` | `12 Lake Road` |
| `;h` | `Help desk` |
| `;x` | `<i>x</i>` |

`write.html`:

```html
<!doctype html><meta charset="utf-8">
<textarea id="t" rows="4"></textarea> <output id="n">0</output>
<input id="s" maxlength="20"> <input id="p" type="password">
<div id="e" contenteditable="true" style="border:1px solid"></div>
<button id="add">Add field</button>
<script>
t.oninput = () => n.value = t.value.length;
add.onclick = () => document.body.append(document.createElement("textarea"));
</script>
```

## Build and check

1. In the textarea type `;hi` and Space: `Hello , thank you.`, count 18. Type `Sam`: `Hello Sam, thank you.`, count 21. Clear it, expand `;hi` again and press Backspace: `;hi ` returns with the cursor at the end.
2. Clear after each try. `a;h `, `;H ` and `;hx ` stay as typed. Type `one two`, put the cursor before `two`, and type `;h `: the result is `one Help desktwo`.
3. In the text input, `;sig ` gives `Regards, Mira Rao`. Clear it and type `Dear team: ;sig `: nothing expands. The password box keeps `;h `.
4. In the editable box, `;addr ` gives `12 Lake Road`; clear it and `;x ` shows literal tags. A newly added field expands `;h`. Reload the extension and page: snippets remain. Only `storage` is listed.

## Hints

- Inputs and editable boxes report the cursor in different ways.
- An editable box may store a typed space as a non-breaking space.
- One listener on the document also covers later fields.

## Extra challenge

Support two or more cursor stops and move between them with Tab.
