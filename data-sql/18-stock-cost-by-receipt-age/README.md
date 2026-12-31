# 18. Stock Cost by Receipt Age

Build a stock ledger that works out what each sold item cost, using the oldest stock first. This is called FIFO ("first in, first out"). It helps a small shop owner see real profit when buying prices change.

**Time:** about 12–17 hours

Before you start, you should know running totals, transactions (changes that happen all together or not at all), and money stored as whole cents.

## What to build

- Process rows in `seq` order. Each receipt creates a **lot**: units bought together at one unit cost. Lots are per product and named by their receipt's `seq`.
- A sale takes units from the oldest lot with stock left (lowest `seq`), splitting across lots when needed. Record how much came from each.
- Reject a sale larger than current stock, changing nothing.
- A return names the sale in `ref`. Units go back into the lots they came from, the last one taken going back first. Each lot keeps its original age.
- Reject a return that names a rejected or missing sale, or exceeds that sale's units not yet returned.
- A return subtracts revenue (at that sale's price) and cost (of those units) in the return's month.
- Report stock and its value per product, each sale's cost, and revenue, cost and margin (revenue − cost) by month.
- Rerunning from the file gives the same results.

## Sample data

File: [stock.csv](stock.csv). `cents` is unit cost for a receipt and unit price for a sale.

```csv
seq,date,sku,type,qty,cents,ref
1,2027-03-01,TEA,receipt,10,200,
2,2027-03-02,MUG,receipt,4,500,
3,2027-03-03,TEA,receipt,5,260,
4,2027-03-05,TEA,sale,8,400,
5,2027-03-06,MUG,sale,5,900,
6,2027-03-08,TEA,sale,4,400,
7,2027-03-09,MUG,sale,3,900,
8,2027-03-10,TEA,receipt,6,300,
9,2027-03-12,TEA,return,3,,6
10,2027-03-15,TEA,sale,9,420,
11,2027-03-18,MUG,receipt,5,550,
12,2027-03-20,MUG,sale,6,900,
13,2027-03-22,MUG,return,2,,12
14,2027-04-01,TEA,sale,2,420,
15,2027-04-02,MUG,return,4,,7
16,2027-04-03,MUG,sale,1,950,
17,2027-04-05,TEA,return,1,,4
18,2027-04-06,TEA,receipt,3,280,
19,2027-04-08,TEA,sale,10,450,
20,2027-04-09,TEA,sale,4,450,
21,2027-04-10,MUG,return,1,,5
```

## Build and check

1. Process rows 1–6. Row 5 is rejected. Row 4 costs 1600 and row 6 costs 920. TEA has 3 units worth 780; MUG has 4 worth 2000.
2. Continue to row 10. Row 9 returns 2 units to lot 3 and 1 to lot 1 (cost 720). Row 10 costs 2400. TEA has 3 units worth 900; MUG has 1 worth 500.
3. Finish the file. Rows 5, 15, 19 and 21 are rejected. TEA has 1 unit worth 280; MUG has 1 worth 550.

| Month | Revenue | Cost | Margin |
| :--- | ---: | ---: | ---: |
| March | 13680 | 7850 | 5830 |
| April | 3190 | 2010 | 1180 |

4. Append `22,04-12,TEA,return,2,,20` and rerun. Both units go back to lot 18. TEA has 3 units worth 840. April shows revenue 2290, cost 1450, margin 840.

## Hints

- Keep a table of which lot each sale used; returns read it backwards.
- Check: all purchase cost = cost of goods sold + value of stock left.

## Extra challenge

Report how many days the oldest unit of each product has been waiting, on a date you choose.
