# 23. Large List Explorer

Build a list of 50,000 stock items that helps a warehouse worker move around quickly without the page slowing down.

**Time:** about 10–14 hours

Before you start, you should know how to respond to scrolling, position elements, handle key presses, and save a small setting in the browser.

## What to build

- Show the list in an area 640 pixels tall, with rows exactly 32 pixels tall. Keep no more than 40 item rows in the page at once.
- Show a status such as “Rows 1–20 of 50,000” for the fully visible rows, counted within the current list.
- A “Go to item” box accepts an item number. It selects that item, puts it at the top (or as near as the end allows), and moves focus (where key presses go) to the list. Reject blank, fractional, out-of-range, or filtered-out numbers without moving.
- Let users select one row by clicking. In the list, Up and Down move the selection by 1, Page Up and Page Down by 20, and Home and End go to the first and last item. Scroll only as far as needed to show it.
- Filter by category, or show all. Keep the selection if it matches, and put it at the top. Otherwise clear it and go to the top.
- Save the filter and selection. After a reload, put the selected item at the top. If the saved data is unreadable, show all with no selection.
- With no items, show “No items”. At 360 pixels wide, rows keep their height and nothing scrolls sideways.

## Sample data

Generate items 1 to 50,000 in your program. Name each `Item 00001`, `Item 00002`, and so on. The remainder after dividing its number by 4 gives the category:

| Remainder | Category |
| :--- | ---: |
| 1 | Books |
| 2 | Tools |
| 3 | Games |
| 0 | Garden |

## Build and check

1. Show the first rows with status “Rows 1–20 of 50,000”. Scroll to the bottom and check for “Rows 49,981–50,000”. Use the developer tools to confirm there are at most 40 item rows.
2. Enter `0`, `50001`, and `2.5`. Each should be rejected without moving. Go to 25000. Check that it is selected and the status reads “Rows 25,000–25,019”.
3. Press Down 20 times. Item 25020 should be selected, with rows 25,001–25,020. Press Page Down once. Expect Item 25040 and rows 25,021–25,040.
4. Choose Garden. Item 25040 stays selected, with “Rows 6,260–6,279 of 12,500”. Reload and check the same. Choose Tools. The selection clears and Item 00002 is first. Press End and check that Item 49998 is selected. View at 360 pixels wide, then start your program with an empty list and check for “No items”.

## Hints

- The scroll distance and row height tell you which row comes first.
- Keep a tall spacer so the scrollbar behaves as if every row existed.
- Remember the selection by item number, not by the row element.

## Extra challenge

Let one row at a time expand to show details, while scrolling stays accurate.
