# 08. Browser Flow Tests

Build a small workshop booking page and tests that drive it in a real browser. The tests protect visitors from lost bookings, wrong seat counts and controls they cannot use.

**Time:** about 16–22 hours

Before you start, you should know basic HTML, page events, browser storage and tests. You need a tool that can control a browser.

## What to build

- Workshops: Pottery (3 seats), Origami (5) and Baking (0). Show seats left. At 0, show "Full" and disable booking.
- A booking form with name, email and seats. A name needs a non-space character. Email needs exactly one `@` with text on both sides. Seats are digits, from 1 to the smaller of 2 and seats left.
- A valid booking is stored after a 500 ms pretend save, shows `Booked: Origami x 2` (with its own values) and closes the form. Repeated presses make one booking. Tests can hold this save and release it on command, so a second press always lands while the first save is waiting.
- A list of bookings, each with Cancel. Cancel removes only that booking and returns its seats.
- Reload keeps bookings and seats.
- Every action works with Tab and Enter. At 360 pixels wide there is no sideways scrolling.
- One test command that starts each test with empty storage and saves a screenshot on failure.

## Starting page

Build these faults in first; everything else follows the rules above. Show workshop cards in one non-wrapping row, each 200 pixels wide. The form uses a normal submit button. Cancel is plain text with a click handler. `load` returns saved data, or nothing.

```text
seats = load("seats") or {Pottery:3, Origami:5, Baking:0}
bookings = load("bookings") or []
on submit (w is the workshop):
    if name == "": show "Name required"; stop
    if email has no "@": show "Bad email"; stop
    if seatsText is not digits, or its number n is < 1 or > 2:
        show "Bad seats"; stop
    wait 500 ms without blocking; button stays enabled
    add {id: length(bookings)+1, workshop: w, seats: n, name}
    seats[w] = seats[w] - n
    save "bookings"
    show "Booked: " + w + " x " + n; close form
on cancel(booking):
    remove every booking with booking.id
    seats[booking.workshop] = seats[booking.workshop] + 1
    save "bookings" and "seats"
```

Redraw the counts and list after every change.

## Build and check

1. Build the page and one test: Mira, `mira@example.test`, books 2 Origami. It sees `Booked: Origami x 2` and 3 seats left.
2. Test every rule in the browser. Use visible labels or stable test IDs to find things. Find nine faults.
3. Fix them. Wait for visible results, not fixed sleeps. The suite passes 10 runs in a row.
4. From empty storage: book 2 Pottery (1 left); a request for 2 shows `Bad seats`; book 1 (Full). Reload: Full, two bookings. Cancel the 2-seat booking using only the keyboard: 2 left. At width 360 there is no sideways scrolling.

## Hints

- A click from a test tool can succeed on something a keyboard never reaches.
- Test the second press while the first save is still waiting.

## Check your findings

| Action from empty storage | Right | Wrong |
| :--- | ---: | ---: |
| Name is three spaces | `Name required` | booked |
| Email is `@` | `Bad email` | booked |
| Book 2 Pottery, then 2 more | `Bad seats` | -1 left |
| Hold the save, press Enter twice, release, 1 Origami | 1 booking | 2 bookings |
| Book 2 Origami, reload | 3 left | 5 left |
| Book 2 Origami, cancel | 5 left | 4 left |
| Book Origami for Ann, Ben; cancel Ann; book Cai; cancel Cai | Ben remains | list empty |
| Tab to Cancel | focused | unreachable |
| Open at width 360 | no sideways scroll | at least 600 wide |

Every booking in the Ann row is for 1 seat.

## Extra challenge

Run the same tests in a second browser engine and record any differences.
