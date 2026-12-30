# 09. CSV Import Validator

Build an API that checks a stock list in CSV (comma-separated text) form. It helps a shop owner find and fix bad rows before using the data.

**Time:** about 6–9 hours

Before you start, you should know how to receive a request body, read a file a piece at a time, and save records so they survive a restart.

## What to build

- `POST /imports` takes CSV text as the request body. Return `201` with `id`, `totalRows`, `validRows`, `invalidRows`, and `errors`. `GET /imports/{id}` returns `200` with the same report, also after a restart. Return `404` for an unknown ID.
- The first line must be exactly `Name,Quantity`. If it is not, or the body is empty, return `400` with a clear message and save nothing. A file with only the header is valid and has zero rows.
- The header is line 1. Skip blank lines in the row counts, but still give them a line number. Accept both common line endings, LF and CRLF.
- Values never contain quotes, commas, or line breaks, so split each row at every comma. A row without exactly two values has one error, `wrong_field_count`. Otherwise, trim spaces. An empty name gives `missing_name`. A quantity that is not made only of digits 0–9 gives `bad_quantity`. A row can have both.
- Each error has `line` and `reason`. Sort by line, with the name error first. Return only the first 100 errors, but count every invalid row.
- Read the body in pieces of a fixed number of bytes that you can change. A line may be split between pieces. The result must not depend on the piece size.

## Sample file

Save this as `stock.csv`, with a line break after the last line. Line 6 is blank.

```csv
Name,Quantity
Tea,3
Rice,-1
,5
Salt,0

Sugar,two
,x
Oil,4,extra
```

## Build and check

1. Check the sample. Get `201` with 7 total, 2 valid, and 5 invalid rows. The six errors are: line 3 `bad_quantity`, line 4 `missing_name`, line 7 `bad_quantity`, line 8 `missing_name`, line 8 `bad_quantity`, and line 9 `wrong_field_count`. Read it back by ID.
2. Check the header. Change it to `Name,Qty` and get `400`. Send an empty body and get `400`. Send only the correct header and get `201` with zero rows and no errors.
3. Change the piece size. Import the sample with pieces of 1 byte, 7 bytes, and 64,000 bytes. All three reports match step 1, apart from `id`.
4. Go large. Write a script that makes a file with the header once, then lines 2–9 repeated 100,000 times. Expect 700,000 total, 200,000 valid, and 500,000 invalid rows. There are 100 errors, and the last is line 136, `missing_name`. Restart and read the report again.

## Hints

- Keep the unfinished end of one piece for the next one.
- Your line counter must continue across pieces.
- You do not need to hold all rows or errors in memory.

## Extra challenge

Save the good rows and offer all rejected rows as a separate downloadable file.
