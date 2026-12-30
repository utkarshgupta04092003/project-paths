# 10. Small SQL Database Engine

Build a database that understands a small part of SQL (a language for working with tables). It helps you see how queries become file reads and results.

**Time:** about 30–40 hours

Before you start, you should know how to tokenize and parse text, save files safely, and build a lookup map or tree. Use no database or SQL parsing library.

## What to build

- Support `CREATE TABLE`, one-row `INSERT INTO t VALUES`, `SELECT` (`*` or columns, `WHERE` comparisons joined by `AND`, one `ORDER BY ... [ASC|DESC]`, ascending by default, `LIMIT`), and `DELETE FROM t [WHERE]`. Statements end with `;`.
- Types are `INT` and `TEXT`, never empty (NULL). Text uses single quotes; `''` means one quote. `|` and line breaks are rejected. Text compares by bytes.
- One `INT` column may be `PRIMARY KEY` (unique). `WHERE key = number` must use your own index (fast lookup).
- Rows keep insertion order, including ties. Print values joined by `|`, then `(N rows)`. Other commands print `ok`, `inserted 1`, or `deleted N`.
- Errors print `error: KIND`: `syntax`, `no_such_table`, `no_such_column`, `table_exists`, `type_mismatch`, `duplicate_key`, `count_mismatch`, `bad_value`. They change nothing.
- Save each table in `data/NAME.tbl`: header `name|column:TYPE[:PK]|...`, then one row per line. Replace files safely after deletes.
- A stats mode prints `rows read: N` after queries. A scan reads every row; a key lookup reads 1 or 0.

## Sample data

```sql
CREATE TABLE books (id INT PRIMARY KEY, title TEXT, year INT, shelf TEXT);
INSERT INTO books VALUES (1, 'Blue Harbor', 1998, 'A');
INSERT INTO books VALUES (2, 'River Maps', 2005, 'B');
INSERT INTO books VALUES (3, 'Garden Notes', 2012, 'A');
INSERT INTO books VALUES (4, 'Small Planets', 2005, 'C');
INSERT INTO books VALUES (5, 'Night Trains', 1998, 'B');
INSERT INTO books VALUES (6, 'Mira''s Atlas', 2020, 'A');
```

## Build and check

1. Load the sample. `SELECT * FROM books WHERE id = 4;` gives `4|Small Planets|2005|C`, `(1 rows)`. `WHERE title < 'N'` lists Blue Harbor, Garden Notes, Mira's Atlas.
2. `SELECT title, year FROM books WHERE year >= 2005 AND shelf != 'C' ORDER BY year DESC;` gives Mira's Atlas, Garden Notes, River Maps. `SELECT id FROM books ORDER BY year LIMIT 3;` gives 1, 5, 2.
3. Reinserting ID 1 gives `duplicate_key`; selecting `price` gives `no_such_column`; `year = '2005'` gives `type_mismatch`; `SELECT title FORM books;` gives `syntax`. `DELETE FROM books WHERE year < 2005;` deletes 2. After restart, IDs are 2, 3, 4, 6.
4. Generate table `nums (n INT PRIMARY KEY, g INT)` with n from 1 to 20000 and g = n mod 10. Querying `n = 19999` reads 1 row. `g = 3 ORDER BY n DESC LIMIT 2` returns 19993 and 19983 after reading 20000. `n = 20001` reads 0. Exit on purpose before a delete renames its new file: all rows remain. Then delete `g = 0`: 2000 rows, and `n = 10` returns none.

## Hints

- Turn each statement into a small data structure before running it.
- Filter, then sort, then limit, then choose columns.

## Extra challenge

Add an inner join of two tables on equal columns.
