# 07. Book Exchange Board

Build a board where readers list books and offer swaps. It helps people pass on finished books and find new ones.

**Time:** about 14–20 hours

Before you start, you should know how to link records to their owners, check the signed-in user on the server, and update several records as one action.

## What to build

- A reader can add a book. Title and author are required. Everyone sees each book's title, author, owner, and status: **Available** or **In swap**.
- A reader can offer one of their Available books for another reader's Available book. The request starts as **Pending**, and both people can see it.
- Only the owner of the wanted book can accept or decline.
- Accepting makes both books In swap. Every other Pending request using either book becomes **Declined**, with the reason "Book already in a swap".
- The server rejects requests for your own book, offers of a book you do not own, repeat Pending requests for the same two books, and requests using a book In swap.
- If two accepts that share a book arrive together, only one succeeds. Everything stays after a reload or restart.

Use simple test accounts for Mira, Dev, and Noor.

## Sample books

| Title | Author | Owner |
| :--- | ---: | ---: |
| Blue Harbor | L. Moreno | Mira |
| River Maps | A. Costa | Mira |
| Garden Notes | T. Okafor | Dev |
| Small Planets | R. Haddad | Dev |
| Night Trains | S. Iyer | Noor |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Add each book from its owner's account. All five are Available. A book with a blank author shows an error and is not added.
2. Dev offers Garden Notes for Blue Harbor. Noor offers Night Trains for Blue Harbor. Mira sees two Pending requests. Dev's repeat of his request is rejected. From Dev's session, send a request straight to the server (skipping the page) to accept his own offer. It stays Pending.
3. Mira accepts Dev's offer. Noor's request is Declined with the reason. Blue Harbor and Garden Notes are In swap. Restart the server and check again. From Noor's session, send a request straight to the server offering Night Trains for Blue Harbor. No request is created.
4. Dev offers Small Planets for Night Trains. Mira offers River Maps for Night Trains. In two sessions as Noor, accept one offer in each at the same moment. Exactly one is Accepted and the other Declined. Four books are now In swap and one is Available.

## Hints

- List each request state and who may change it.
- A book's status may change between loading the page and clicking a button.

## Extra challenge

Let a requester cancel a Pending request with a reason the owner can see.
