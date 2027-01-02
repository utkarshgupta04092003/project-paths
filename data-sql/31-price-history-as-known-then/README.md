# 31. Price History as Known Then

Build a price book that can answer two different questions: "what should the price have been?" and "what did we think it was at the time?" It helps a shop explain old receipts after prices were corrected.

**Time:** about 12–17 hours

Before you start, you should know date filters, window functions (such as picking the newest row per group) and transactions.

## What to build

- Each entry has two dates: `valid_from` (when the price starts to apply) and `recorded_on` (when the shop wrote it down). Using both is called **bitemporal** data.
- Entries are only added, never edited. Reject a price below 0, or a `recorded_on` earlier than that of the last accepted entry.
- A blank price cancels that product's price for that `valid_from`.
- To find a price for a product on a day, as known on date K:
  1. Keep entries with `recorded_on` on or before K.
  2. For each `valid_from`, keep only the newest: latest `recorded_on`, then highest entry number.
  3. Drop cancelled ones.
  4. Take the latest `valid_from` on or before the day. If none exists, answer `none`.
- For each sale, show `then` (known on the sale day), `now` (known from all entries), and `adjustment`: `(now − charged) × qty`.
- Mark `till error` when `then` exists and differs from `charged`. If `now` is `none`, show `no price` and no adjustment.

## Sample data

Files: [prices.csv](prices.csv), [sales.csv](sales.csv). Amounts are in cents.

## Build and check

1. Load. Expect 11 entries; 12 and 13 are rejected.
2. Look up prices. Tea on 01-15 is 100 as known 01-31, but 120 as known 02-01. Mug on 01-15 is 500 as known 01-09, 450 as known 01-24, and 500 again as known 01-25.
3. Build the sales report:

| Sale | Then | Now | Charged | Adjustment | Till error |
| :--- | ---: | ---: | ---: | ---: | ---: |
| S1 | 100 | 120 | 100 | 40 | no |
| S2 | 450 | 500 | 450 | 50 | no |
| S3 | none | 900 | 850 | 50 | no |
| S4 | 130 | 135 | 130 | 15 | no |
| S5 | 500 | 500 | 450 | 100 | yes |
| S6 | 900 | 900 | 900 | 0 | no |
| S7 | 135 | 135 | 135 | 0 | no |
| S8 | 550 | 550 | 500 | 50 | yes |
| S9 | none | none | 200 | no price | no |

   The adjustments total 305.

4. Add `14,mug,2027-02-20,2027-01-15,470`. Now S2 adjusts by 20 and S5 by 40, and the total is 215. No `then` value changes. Run the report with "now" set to K = `2027-02-19`: you must get 305 again.

## Hints

- Do the steps in order. Dropping cancelled rows too early brings old prices back.
- Write the lookup once, with the day and K as inputs.

## Extra challenge

Given two K dates, list every sale whose adjustment differs between them, and the entries that caused it.
