# 06. Local Event RSVP Hub

Build a site where a host posts events and guests reply Yes or No. It helps the host plan seats and guests notice changed plans.

**Time:** about 12–16 hours

Before you start, you should know how to save related records on a server and check which user is signed in.

## What to build

- The host can create and edit events with a title, date, time, place, and number of places (the most Yes replies allowed). List the earliest event first.
- A guest can reply Yes or No and change it later. Keep one current reply per guest per event.
- Everyone sees the totals and places left. The host also sees names.
- When the date, time, or place changes, guests who replied see the old and new values until they mark the notice as seen. Replies are kept.
- The server lets only the host edit events. It never accepts more Yes replies than places, even when two arrive together, or lets places drop below the current Yes count.
- Events, replies, and unseen notices stay after a reload or restart.

Use simple test accounts: Katie (host), and Asha, Lee, and Omar (guests).

## Sample events

| Title | Date | Time | Place | Places |
| :--- | ---: | ---: | ---: | ---: |
| Art meetup | Saturday 2027-03-13 | 10:00 | Room 4 | 2 |
| Chess evening | Friday 2027-03-19 | 18:00 | Library | 10 |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. As Katie, add both events. Art meetup appears first, with Yes 0, No 0, and 2 places left.
2. For Art meetup, Asha replies Yes and Lee replies No. Katie sees Yes 1, No 1, and 1 place left. Lee changes to Yes, leaving 0 places. Omar tries Yes and sees that the event is full, then replies No. Restart the server: Yes 2 (Asha, Lee), No 1 (Omar).
3. Katie moves Art meetup to Sunday 2027-03-14. All three guests see a notice showing the old and new dates. Asha marks hers as seen and reloads: it is gone, but Lee still has his. Asha changes to No: Yes 1, No 2, 1 place left.
4. Asha and Omar both choose Yes at the same moment. Exactly one succeeds: Yes 2, No 1. Then, from Omar's session, send a request straight to the server (skipping the page) to change the place to Room 9. It is rejected, and the place is still Room 4.

## Hints

- Totals can be counted from the saved replies.
- What could happen between checking for a free place and saving the reply?

## Extra challenge

Let the host ask guests to confirm again after a date change.
