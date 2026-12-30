# 04. Monthly Report from Messy Files

Combine sales files from three market stalls, each written differently, into one April report. It helps the owner stop copying numbers by hand.

**Time:** about 9–13 hours

Before you start, you should know how to parse delimited text (values split by a chosen character), convert dates and numbers yourself, and write grouped SQL queries.

## What to build

- Read all three files into one table. Match columns by header name, not position.
- Store money as whole cents (100 cents make 1 coin). `north` dates are year-month-day, `south` day/month/year with a comma as the decimal mark, and `east` month-day-year.
- Trim item names and ignore case. `tea` and `tea leaves` mean Tea; `bread` and `loaf` mean Bread; `honey` means Honey.
- Check date, item, then quantity. The first failure gives the reason: `bad_date`, `unknown_item`, or `bad_quantity` (not a whole number above 0).
- Then mark valid rows outside April 2030 `out_of_month`. Then mark a repeated `ref` within the same stall `duplicate`, keeping the first.
- Report units and revenue by item and by stall, each item's share to one decimal place (halves round up), and every excluded row with file, line, and reason.
- A missing file or header stops the run with a clear message. The last good report stays.

## Sample files

`north.csv`:

```csv
ref,date,item,qty,unit_price
N1,2030-04-02,Tea,4,2.50
N2,2030-04-05,Honey,1,6.00
N3,2030-04-09,bread ,3,3.20
N4,2030-03-31,Tea,2,2.50
N5,2030-04-12,Honey,two,6.00
N2,2030-04-05,Honey,1,6.00
N6,2030-04-30,Tea,1,2.50
```

`south.csv`:

```text
Ref;Day;Product;Units;Price
S1;03/04/2030;TEA;2;2,50
S2;31/04/2030;Bread;1;3,20
S3;15/04/2030;Loaf;5;3,00
S4;01/05/2030;Honey;2;6,00
S5;22/04/2030;Honey;3;5,50
S6;22/04/2030;Jam;1;4,00
```

`east.csv` gives the total for each line, not the unit price:

```csv
quantity,item,line_total,ref,sold_on
2,Honey,12.00,E1,04-07-2030
6,Bread,18.00,E2,04-18-2030
0,Tea,0.00,E3,04-20-2030
4,Tea leaves,9.00,E4,04-11-2030
3,bread,9.60,E5,04-25-2030
1,Honey,6.00,N1,04-28-2030
```

## Build and check

1. Load all 19 data rows. Expect 12 accepted and 7 excluded.
2. Check reasons: `bad_quantity` 2 (N5, E3), `bad_date` 1 (S2), `unknown_item` 1 (S6), `out_of_month` 2 (N4, S4), and `duplicate` 1 (second N2).
3. Check totals: north 28.10, south 36.50, east 54.60, overall 119.20. Bread is 17 units, 52.20, 43.8%; Honey 7, 40.50, 34.0%; Tea 11, 26.50, 22.2%.
4. Run twice and get the same totals. Add `S7;30/04/2030;loaf;1;3,00` to get 122.20, with Bread 55.20. Then rename `east.csv` and run. It fails, and the 122.20 report remains.

## Hints

- Keep the original text of every row beside the converted values.
- Write one small converter per file, then share all later rules.

## Extra challenge

Move each file's format rules into a settings file, then add a fourth stall without changing code.
