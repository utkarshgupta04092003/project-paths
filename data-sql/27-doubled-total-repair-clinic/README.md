# 27. Doubled Total Repair Clinic

A shop's order report shows totals that are far too high. Find out why, repair it, and add checks that catch the problem again. It helps anyone whose report joins several detail tables.

**Time:** about 6–9 hours

Before you start, you should know inner and outer joins, `SUM` and grouped queries.

## What to build

- Load orders, items and payments as they are, repeats included. Load empty cells as `NULL` (no value).
- Item total is `qty × cents` over lines not cancelled. Two equal lines are both real.
- Net paid is `ok` payments minus `ok` refunds. Failed rows count for nothing. Rows repeating the same `ref` are one payment.
- Balance is item total minus discount minus net paid. A blank discount is 0, and a discount applies once per order.
- Status: `empty` (no counted lines and no `ok` rows), `paid` (balance 0), `owes` (above 0) or `credit` (below 0).
- Show every order, and grand totals. List payments for unknown orders separately.
- A self-check compares each grand total with the same total from its one source table, without joins, and reports any difference. The payments source includes unknown orders, so add their net to the report's total first.

## Sample data

Files: [orders.csv](orders.csv), [items.csv](items.csv), [payments.csv](payments.csv). This is the broken report:

```sql
SELECT o.order_id, SUM(i.qty * i.cents), SUM(p.cents), SUM(o.discount_cents)
FROM orders o
JOIN items i ON i.order_id = o.order_id
JOIN payments p ON p.order_id = o.order_id
GROUP BY o.order_id;
```

## Build and check

1. Run the broken report. It shows only O1, O2, O3 and O5, built from 18 joined rows. O1 shows items 3000 and payments 2000. O2 shows 2200, 1500 and discount 600.
2. Try a popular patch: skip cancelled lines and use `SUM(DISTINCT ...)` for items and payments. O2 now shows items 300 and payments 250, and O5 shows items 500. All three are wrong. Explain why.
3. Write the correct report:

| Order | Items | Discount | Net paid | Balance | Status |
| :--- | ---: | ---: | ---: | ---: | ---: |
| O1 | 1000 | 0 | 1000 | 0 | paid |
| O2 | 600 | 100 | 500 | 0 | paid |
| O3 | 600 | 0 | 500 | 100 | owes |
| O4 | 700 | 0 | 0 | 700 | owes |
| O5 | 1000 | 50 | 1000 | -50 | credit |
| O6 | 0 | 0 | 300 | -300 | credit |
| O7 | 0 | 0 | 0 | 0 | empty |
| Total | 3900 | 150 | 3300 | 450 | none |

   P11 (400) is listed as unknown. The payments self-check compares 3300 + 400 with 3700.

4. Add the item line `O6,1,mat,1,300,`. O6 becomes `paid`, the items total 4200 and the balance total 750. The broken report now shows O6 correctly. Write down why one line with one payment is a useless test for this bug.

## Hints

- Count the rows per order after each join.
- Bring each detail table to one row per order before joining.
- Think about which table your self-check must not share with the report.

## Extra challenge

Add a shipments table with several rows per order, and show that your design needs one new step and no changes to the old ones.
