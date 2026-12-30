# 14. Batch Invoice Formatter

Render individual text invoices from a batch file.

**Time:** about 8–11 hours

Before you start, you should know file I/O and plain text formatting.

## What to build

- Read money as integer cents.
- Group rows by invoice ID.
- Require quantity greater than zero.
- Reject the complete invoice if any of its rows is invalid.
- Keep remaining invoices independent.

## Sample fixture

Rows (invoice,item,cents,quantity): A,Pencil,35,3; A,Folder,225,2; B,Clip,10,0; C,Pad,300,1.

## Build and check

1. Group rows into A,B,C and preserve item input order.
2. Render A with line totals 105 and 450 and total 555 cents.
3. Reject B and render C with 300 cents.
4. Run again and confirm A and C are replaced deterministically with no duplicate files.

## Hints

- Validate all rows for an invoice before writing its output.

## Extra challenge

Add cents-based tax rounded once per invoice.
