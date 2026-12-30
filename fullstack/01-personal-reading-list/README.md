# 01. Personal Reading List

Build a web app where a reader can keep track of books they plan to read and books they have finished.

**Time:** about 6–8 hours

Before you start, you should know how to make a web page, read input from a form, and send a request to a server.

## What to build

- Show each saved book's title, author, and reading status.
- Let the reader add a book. Require both a title and an author. New books start as **To read**.
- Let the reader mark a book **Finished** or change it back to **To read**.
- Let the reader choose **All**, **To read**, or **Finished**. Show a message when the selected list is empty.
- Send changes to the server and save them there. Reloading the page or restarting the server should keep the books and their statuses.
- Have the server check the title and author before saving. If a save fails, show a clear message and keep the text the reader typed so they can try again.

## Build and check

1. Open the app with an empty reading list. Check that it shows a message.
2. Add “Pride and Prejudice” by Jane Austen and “Frankenstein” by Mary Shelley. Both should appear under **To read**. Reload the page and check that both books are still there.
3. Mark “Frankenstein” as **Finished**. Only “Frankenstein” should appear under **Finished**, and only “Pride and Prejudice” should appear under **To read**. Restart the server and reload the page. Check that “Frankenstein” is still finished. Change it back to **To read** and check that the **Finished** list is empty.
4. Try to add a book with a blank author. Check that the app shows an error and the book is not saved. Then stop the server while the page is open and try to add a book. Check for an error message, check that the text is still in the form, and make sure the new book does not appear in the saved list.

## Hints

- Write down what the page needs to send when someone adds a book or changes its status.
- Give each book its own ID so you can update the right book when two titles match.
- Wait for the server to confirm a save before updating the list on the page.

## Extra challenge

Add a search box for titles and authors. Make sure search also works when **To read** or **Finished** is selected.
