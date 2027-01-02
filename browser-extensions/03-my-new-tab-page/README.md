# 03. My New Tab Page

Build your own new tab page with a clock, a greeting, quick links and one goal for today. It helps you open favorite pages without distraction.

**Time:** about 8–12 hours

Before you start, you should know HTML forms, dates and times in JavaScript and how to redraw a list.

## What to build

- Replace the new tab page (`chrome_url_overrides`). Ask only for `storage`, to keep settings.
- Greet by local time: `Good morning` from 05:00 to 11:59, `Good afternoon` from 12:00 to 17:59, otherwise `Good evening`. Add `, ` and the saved name unless it is blank.
- Show the time in a saved 24-hour (`00:05`) or 12-hour (`12:05 AM`) style.
- Keep up to 8 links, shown in your order, with remove, move up and move down. Trim titles. A blank title becomes the host name; over 30 characters is rejected.
- A link address must be a full `http:` or `https:` address. Reject an address already listed, comparing the parsed forms.
- Today's goal shows only on the local date it was saved.
- For testing, `?now=2027-03-05T23:59` on your page's own address replaces the clock.
- Update every open new tab page when a setting changes.

## Sample links

Enter these in order. Where an address starts with `/`, type `http://localhost:8000` before it.

| Title | Address |
| :--- | ---: |
| `Library` | `/library.html` |
| `  Timetable  ` | `/timetable.html` |
| (blank) | `/menu.html` |
| `Library again` | `HTTP://LOCALHOST:8000/library.html` |
| `Bad` | `javascript:alert(1)` |
| `Bare` | `localhost:8000/x` |
| `<img src=x onerror=alert(1)>` | `/notes.html` |
| `A title that is far too long to fit` | `/long.html` |
| `Sport` | `/sport.html` |
| `Bus` | `/bus.html` |
| `Clubs` | `/clubs.html` |
| `Music` | `/music.html` |
| `Art` | `/art.html` |

Test page, saved as `library.html`:

```html
<!doctype html><meta charset="utf-8"><title>Library</title><h1>Library</h1>
```

## Build and check

1. Open a new tab (say yes if the browser asks to keep your page). With name `Asha`, try `?now=` at 04:59, 05:00, 12:00 and 18:00: evening, morning, afternoon, evening, each followed by `, Asha`. At 00:05 both clock styles match the examples.
2. Enter the table. Eight links appear: Library, Timetable, localhost, the `<img ...>` text, Sport, Bus, Clubs, Music. Rejected: the repeat, both bad addresses, the long title and Art (full). No alert appears. The Library link opens the test page.
3. Move Bus up twice, remove Timetable, then add Art. The order is Library, localhost, Bus, `<img ...>`, Sport, Clubs, Music, Art. Move up on Library changes nothing.
4. At `?now=2027-03-05T23:59` save goal `Finish maps`. It shows at that time, but not at `?now=2027-03-06T00:00`. Reload the extension: name, clock style and links remain. A second open page follows a name change. Only `storage` is listed.

## Hints

- `new URL(text)` accepts more than you expect. Check its `protocol`.
- A date in UTC can differ from your local date.

## Extra challenge

Add export and import of the settings as a file, checked by the same rules.
