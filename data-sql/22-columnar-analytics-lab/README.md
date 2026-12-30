# 22. Columnar Analytics Lab

Measure how a local analytical query reads only useful parquet data.

**Time:** about 16–22 hours

Before you start, you should know SQL filters and file layout.

## What to build

- Generate one file per region and keep the region in each directory name.
- Query all region files through the same table definition.
- Compare scanned files using the plan or scan counters.
- Guarantee equal answers for filtered CSV and parquet.

## Sample fixture

Generate region north, south, west with 100 rows each, IDs 1 through 100 per region; cents = 10 × ID. Include a 200-character notes field. For parquet write one directory per region and one file in each.

## Build and check

1. Confirm each file has 100 records and the whole data has 300.
2. Sum cents in north for IDs 1–10: the answer is 550 across CSV and parquet.
3. Filter on the partition field and inspect the scan: north is the only data file selected for the parquet plan.
4. Select the same aggregate without the region filter: the sum is 1650 for IDs 1–10 and all three partitions are selected.

## Hints

- Project just the fields the query uses. Report exact file counts separately from machine-dependent timing.

## Extra challenge

Create larger row groups and demonstrate a filter where min/max statistics skip an entire group.
