# 14. Batch Invoice Formatter

Build a tool that turns a list of sold items into one text invoice per order. It helps a small shop bill many customers without typing or adding by hand.

**Time:** about 8–12 hours

Before you start, you should know how to read CSV (comma-separated text), group records in a map, fill a text template, and calculate money with whole cents.

## What to build

- `invoice BATCH --template FILE --out DIR [--apply]` groups rows by invoice ID, keeping item order. Without `--apply`, write nothing.
- Check each row in this order. ID: capitals, digits or `-` (`bad id`). Customer: not empty (`bad customer`), and the same as earlier rows of that ID (`customer differs`). Item: not empty (`bad item`). Price in cents: whole number, 0 or more (`bad price`). Quantity: whole number, 1 or more (`bad quantity`). One bad row rejects the whole invoice, reported at its first bad row.
- Discount is 10% if the subtotal is 1000 cents or more. Then tax is 8% of what remains. Round each to whole cents, halves up.
- `{{lines}}` becomes `QTY x ITEM @ PRICE = TOTAL` lines. Money shows two decimals. Replace placeholders in one pass, so inserted text is never replaced again. An unknown placeholder is an error.
- Write `DIR/ID.txt` with LF line endings, even from a CRLF template, ending with one line break. When applying, delete an old file for a rejected valid ID and print `removed ID.txt`.
- Print `ID: TOTAL` or `rejected ID: line N: REASON`, in order of first appearance, then `W to write, R rejected` (or `W written, ...`).
- Exit with 0 if all pass, 1 if any are rejected, 2 for bad usage, template or file.

## Sample files

`batch.csv` (the header is line 1):

```text
invoice,customer,item,cents,qty
A-1,Rina,Pencil,35,3
B-2,Omar,Clip,10,0
A-1,Rina,Folder,225,2
C-3,{{total}} Ltd,Pad,300,1
D-4,Lena,Lamp,500,2
E-5,Paul,"Tape, wide",333,3
F-6,Ivo,Marker,125,1
F-6,Ivy,Marker,125,1
G-7,Sara,Chair,1.50,1
../H,Max,Box,100,1
I-8,Noor,Sticker,0,5
J-9,Tom,Glue,-5,1
B-2,Omar,Stapler,450,1
K-10,Ada,Frame,1005,1
```

`template.txt`:

```text
INVOICE {{id}}
Customer: {{customer}}

{{lines}}

Subtotal: {{subtotal}}
Discount: {{discount}}
Tax: {{tax}}
Total: {{total}}
```

## Build and check

1. Preview. Expect totals A-1 5.99, C-3 3.24, D-4 9.72, E-5 10.79, I-8 0.00, K-10 9.76. Rejected: B-2 line 3 `bad quantity`, F-6 line 9 `customer differs`, G-7 line 10 `bad price`, `../H` line 11 `bad id`, J-9 line 13 `bad price`. It ends `6 to write, 5 rejected`, exit code 1.
2. Apply. Six files appear. `A-1.txt` has `3 x Pencil @ 0.35 = 1.05`, `2 x Folder @ 2.25 = 4.50`, subtotal 5.55, discount 0.00, tax 0.44, total 5.99.
3. `C-3.txt` shows `Customer: {{total}} Ltd`. Discounts are 1.00 for D-4, 1.01 for K-10 and 0.00 for E-5.
4. Save the template with CRLF and apply again: identical files. Set D-4's quantity to 0: `D-4.txt` is removed, ending `5 written, 6 rejected`. A template containing `{{due}}` exits with 2 and changes nothing.

## Hints

- Validate a whole invoice before calculating or writing it.
- Never build a file path from an unchecked ID.

## Extra challenge

Add an optional tax rate for each item, and define how to round it.
