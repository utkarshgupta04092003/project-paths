# 02. Library Catalog API

Build an API that lets a library app search and browse a catalog a few books at a time.

**Time:** about 4–6 hours

Before you start, you should know how to return JSON from an HTTP API and read query values from a URL.

## What to build

- Give each book an ID, title, author, and genre.
- Use GET /books to list books. Accept an optional q value to search part of a title or author, ignoring upper and lower case. Accept an optional genre filter. When both are set, apply both.
- Sort by title from A to Z. If titles match, sort those books by ID.
- Accept page and limit. Start at page 1 with 10 books per page. Accept whole numbers above zero and set a maximum limit of 50. Return a 400 error when a value is outside these rules.
- Return the books on the requested page, the page number, and the total number of matches before paging. Return an empty book list for pages past the end.

## Sample catalog

| ID | Title | Author | Genre |
| --- | --- | --- | --- |
| 1 | Blue Harbor | Mira Das | Mystery |
| 2 | Cloud Garden | Dev Shah | Fiction |
| 3 | Lost Maps | Mira Das | Fiction |
| 4 | River Notes | Arya Rao | Nature |

## Build and check

1. List the books with a limit of 2. Page 1 should contain Blue Harbor and Cloud Garden. Page 2 should contain Lost Maps and River Notes. Both should report four matches.
2. Search for “MIRA” with genre Fiction. Only Lost Maps should appear. The total should be one.
3. With the same search, ask for page 2 with a limit of 2. Check for an empty list and a total of one. Try page 0 and limit 51. Each should return 400.
4. Add another book named Blue Harbor with ID 5. Check that ID 1 appears before ID 5.

## Hints

- Filter before counting and paging.
- Use a fixed sort order so a book stays in the same place when the catalog has not changed.

## Extra challenge

Allow sorting by author while keeping a clear rule for breaking ties.
