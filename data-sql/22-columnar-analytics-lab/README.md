# 22. Columnar Analytics Lab

Build the same sales data in two forms, CSV and Parquet, and measure how much of it a query must read. It helps someone with slow reports decide how to lay out their files.

**Parquet** is a free, open file format. A CSV file stores one row after another. Parquet stores each column's values together, in blocks called **row groups**, with the smallest and largest value of each block. A tool can then skip columns and blocks it does not need.

**Time:** about 10–16 hours

Before you start, you should know SQL filters and grouping, and how to write a small script. DuckDB and the Python library PyArrow are free, offline tools that can do this.

## What to build

- Start from [sales.csv](sales.csv), 36 rows. Make a large copy with 1,024 repeats: for repeat `k` from 0 to 1023, the new `sale_id` is `sale_id + 36 × k`; other values stay. Add a `note` column of 200 letters `x`.
- An empty `qty` or `cents` cell means unknown. Keep it as `NULL` (no value), not 0. Sums skip it.
- Write three forms: one CSV file; Parquet split into folders by region, then month (**partitions**, one file each); and one Parquet file sorted by `sale_id` with row groups of 12,288 rows.
- One command runs the same queries on all three and fails if answers differ.
- Record files or row groups read, using your tool's query plan (the steps it ran) or the file metadata. Report timings separately; they differ by computer.

## Sample data

IDs 1–12 are north, 13–24 south, 25–36 west. Within each region the months are `2027-01` (first four rows), `2027-02`, then `2027-03`. Sales 7 and 30 have unknown amounts.

```csv
sale_id,region,month,product,qty,cents
1,north,2027-01,tea,2,400
2,north,2027-01,mug,3,1500
7,north,2027-02,pot,,
13,south,2027-01,tea,3,600
30,west,2027-02,mug,,
36,west,2027-03,tin,3,900
```

## Build and check

1. On the 36 rows, sum `cents`: all 30900; north 9600, south 11400, west 9900; mug 7500; north in February 2000.
2. Make the large data. Expect 36,864 rows, 2,048 unknown amounts, total 31641600. North is 9830400, mug 7680000, north February 2048000. The CSV exceeds 7 MB, and each Parquet form is smaller.
3. Check the partitions: 9 files of 4,096 rows. A north filter reads 3 files; north and February reads 1; a mug filter reads all 9. All sums match the CSV.
4. Inspect the sorted file: 3 row groups, with `sale_id` ranges 1–12288, 12289–24576, 24577–36864. For `sale_id <= 36`, only the first can match, and the sum is 30900. Then write the same rows in random order and compare the ranges: explain why groups can no longer be skipped.

## Hints

- Tell your CSV reader the column types; guessing can turn a month into a date.
- Partition values live in folder names, so your reader must be told to read them back.

## Extra challenge

Partition by `sale_id` instead, and explain what goes wrong with thousands of tiny files.
