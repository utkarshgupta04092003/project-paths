# 07. Page Notes

Build an extension that keeps a private note for each page address. It helps you remember why a page mattered when you return.

**Time:** about 10–14 hours

Before you start, you should know URL parts, JSON (a text format for data), `storage` and messages between extension parts.

## What to build

- The popup shows and saves the current page's note, up to 500 characters. Saving blank text deletes it.
- An address key (the address used to find a note) drops the fragment (`#...`) and parameters starting `utm_`, then sorts the rest by name. Repeated names keep their order. Scheme, host, port and path stay.
- A tab with a note shows badge `1`.
- A notes page lists notes, newest change first, searches text and address ignoring case, and deletes after confirmation.
- It exports and imports a JSON list of `url`, `text` and `updatedAt`.
- Import makes keys by the same rule. Skip blank text, text over 500 characters and non-web addresses. For one key, the later time wins; a tie keeps the existing note. A file that is not a JSON list changes nothing.
- Ask only for `storage`. The content script matches `http://localhost/*`.

## Sample data

`page.html`, served on ports 8000 and 8001:

```html
<!doctype html><meta charset="utf-8"><title>Course page</title><h1>Course</h1>
```

`notes.json`, where `P` must be written as `http://localhost:8000/page.html`:

```json
[
{"url":"P?id=1#x","text":"Old copy","updatedAt":"2020-01-01T00:00:00Z"},
{"url":"P?id=3","text":"Bring ID card","updatedAt":"2026-01-10T09:00:00Z"},
{"url":"P?utm_x=1&id=3","text":"Bring two ID cards","updatedAt":"2026-01-12T09:00:00Z"},
{"url":"P?id=4","text":"<b>Room 4</b>","updatedAt":"2026-01-11T09:00:00Z"},
{"url":"P?id=5","text":"   ","updatedAt":"2026-01-11T09:00:00Z"},
{"url":"ftp://example.test/a","text":"No","updatedAt":"2026-01-11T09:00:00Z"}
]
```

## Build and check

1. On `P?id=1` save `Ask about fees`. Badge and note appear there, at `P?id=1#part2` and at `P?utm_source=news&id=1`. Neither appears at `P?id=2` or on port 8001.
2. On `P?b=2&a=1` save `Second`; `P?a=1&b=2` shows it. Save blank there: note and badge go. A 500-character note on `P?id=2` saves; 501 is rejected. Delete that note from the popup.
3. Import `notes.json`. Three notes are listed in this order: id 1 (`Ask about fees`), id 3 (`Bring two ID cards`), id 4 (shown with its tags as text). Search `card` finds one; `ID=` finds three.
4. Export, then import that file: still three notes, unchanged. Import a file holding `[{`: an error appears and nothing changes. Reload the extension: all three remain. Only `storage` is listed.

## Hints

- Write one key function and use it everywhere.
- The popup can ask the content script for the page's address.
- Validate the whole file before saving anything.

## Extra challenge

Let a note attach to a selected sentence and show where that sentence is later.
