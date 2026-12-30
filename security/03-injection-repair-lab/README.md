# 03. Injection Repair Lab

Build a tiny shop with a SQL injection flaw, where typed text changes a database command. Repair it to learn how developers keep private records private.

**Time:** about 8–11 hours

Before you start, you should know basic SQL (`SELECT`, `WHERE`, `ORDER BY`), how to query a database from code, and how to send web requests.

Test only your own app on your computer, using the harmless input shown here.

## What to build

- `GET /products` returns `200` with names of products that are not hidden. Optional `category` must match exactly; an unknown one gives an empty list.
- Optional `sort` may be `id`, `name` or `price`, ascending, with ties by ID. Empty means `id`. Anything else returns `400`.
- `POST /door` takes `name` and `code`. Return `200` with the name only when both match one member, otherwise `401`.
- The fixed app sends every value through query parameters (values kept apart from the SQL text).
- Database error text never reaches the user.

## Sample data

| Product ID and name | Category | Price | Hidden |
| :--- | ---: | ---: | ---: |
| 1 Blue Mug | Mugs | 8 | 0 |
| 2 Green Mug | Mugs | 6 | 0 |
| 3 Oat Biscuits | Food | 3 | 0 |
| 4 Crayon Set | Kids' Corner | 5 | 0 |
| 5 Staff Prize | Mugs | 1 | 1 |

Members by ID: 1 `mira`, code `4821`; 2 `dev`, code `7359`; 3 `noor`, code `1604`. Codes are plain only to keep this lab short; real secrets need password hashing.

Type this weak code in your language. Empty or missing values are empty text.

```text
q = "SELECT name FROM products WHERE hidden = 0"
if category != "": q = q + " AND category = '" + category + "'"
if sort == "": sort = "id"
q = q + " ORDER BY " + sort
door: q = "SELECT name FROM members WHERE name = '" + name +
          "' AND code = '" + code + "' ORDER BY id"
      return the first row, or 401 if none
```

## Build and check

1. Build the weak app. `category=Mugs` gives Blue Mug, Green Mug. Now use `' OR '1'='1` as the category: all five appear. At the door, send name `dev` and that text as the code: it answers `mira`.
2. Add parameters. The same category gives an empty list, and that door request gets `401`. Name `dev` with `7359` gets `200`. Category `Kids' Corner` gives Crayon Set.
3. Restrict sorting. `sort=price` gives Oat Biscuits, Crayon Set, Green Mug, Blue Mug. `sort=price DESC` gets `400`.
4. Turn steps 2 and 3 into automatic tests. Restart and rerun. The database still has five products and three members.

## Hints

- Encode spaces and quotes correctly when putting input in a URL.
- A parameter can hold a value, but not a column name. Choose column names from your own fixed list.

## Extra challenge

Give the app a database account that can only read, and show that a write is refused.
