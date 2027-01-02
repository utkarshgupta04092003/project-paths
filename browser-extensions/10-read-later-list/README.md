# 10. Read Later List

Build a popup that saves pages to read later and counts the unread ones on the icon. It helps readers keep a short list without an online account.

**Time:** about 10–14 hours

Before you start, you should know lists of objects, `storage`, popup events and the background script's life (it can stop at any time).

## What to build

- `Save this page` stores the title and address of a web page (`http:` or `https:`). Refuse other pages with a message.
- Pages are the same if their addresses match without the fragment (`#...`). Saving one again updates its title and address, moves it to the top and marks it unread.
- List newest saves first. Filter by All or Unread and search titles and addresses, ignoring case.
- Opening an item uses a new tab and marks it read. Items can also be marked read or unread.
- Remove has one Undo, restoring the item's position and state, even after the popup closes.
- The badge (icon text) is the unread count, blank at zero. Keep it correct after a reload or browser start.
- All actions work by keyboard. The popup fits 360 pixels.
- Permissions: `activeTab` (read this tab after you open the popup) and `storage` (keep the list).

## Sample saves

`page.html`:

```html
<!doctype html><meta charset="utf-8">
<script>document.title = new URLSearchParams(location.search).get("t")</script>
```

Save in this order. `U` means `http://localhost:8000/page.html?t=`.

| Step | Page |
| :--- | ---: |
| 1 | `UTea` |
| 2 | `UBikes` |
| 3 | `UStars` |
| 4 | `UMaps` |
| 5 | `U%3Cb%3EBold%3C%2Fb%3E` |
| 6 | `UTea#green` |
| 7 | `UKites` |
| 8 | `UBikes` |
| 9 | a blank new tab |
| 10 | `URain` |

## Build and check

1. Save them. Step 9 is refused. The list is Rain, Bikes, Kites, Tea, `<b>Bold</b>`, Maps, Stars, and the badge is `7`. Bold tags are text. Tea opens at `#green`; note that this marks it read, so mark it unread again.
2. Open Kites and mark Maps read: badge `5`. Unread shows Rain, Bikes, Tea, `<b>Bold</b>`, Stars. Searching `ST` under All finds all 7, as every address contains `localhost`; `stars` finds one.
3. Remove Tea: badge `4`. Close and reopen the popup, then Undo: Tea is fourth again, badge `5`. Remove Maps: badge stays `5`; Undo. Save `UKites` again: it moves to the top and the badge is `6`.
4. Reload the extension: badge `6`, same list. Use Tab and Enter to mark one unread item read: badge `5`. Only `activeTab` and `storage` are listed, with no content scripts.

## Hints

- Let storage be the only true copy of the list.
- A reload can clear the badge. Decide which events should set it again.

## Extra challenge

Add tags and a filter that combines one tag with Unread.
