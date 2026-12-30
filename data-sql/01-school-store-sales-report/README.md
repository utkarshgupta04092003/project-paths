# 01. School Store Sales Report

Build a small sales database for a school store and write queries that answer questions about it. It helps the student who runs the store see what sells and what to restock.

**Time:** about 4–6 hours

Before you start, you should know how to install a SQL database, create a table, add rows, and run a basic `SELECT` (a query that reads data).

## What to build

- Create a `products` table and a `sales` table. Each sale names one product, a date, and a quantity.
- The database itself rejects a repeated sale ID, a product that does not exist, and a quantity below 1.
- Revenue is quantity times price. All prices are whole coins.
- Report units and revenue for every product, including products with no sales, shown as 0.
- Report revenue by category and by day.
- List the top three products by revenue. When revenue is tied, sort by name.

Keep every report as a saved query you can run again. No screen or app is needed.

## Sample data

`products.csv` (comma-separated text):

```csv
id,name,category,price
P1,Pencil,Stationery,2
P2,Notebook,Stationery,5
P3,Eraser,Stationery,1
P4,Juice,Snacks,3
P5,Granola Bar,Snacks,4
P6,Water Bottle,Gear,12
P7,Cap,Gear,15
```

`sales.csv`:

```csv
id,date,product_id,quantity
1,2030-03-04,P1,5
2,2030-03-04,P4,4
3,2030-03-04,P2,2
4,2030-03-05,P5,3
5,2030-03-05,P1,10
6,2030-03-05,P6,1
7,2030-03-06,P3,6
8,2030-03-06,P4,2
9,2030-03-06,P2,4
10,2030-03-07,P5,2
11,2030-03-07,P6,2
12,2030-03-07,P1,3
13,2030-03-08,P4,6
14,2030-03-08,P3,2
```

## Build and check

1. Create the tables and load both files. Expect 7 products, 14 sales, 52 units, and total revenue 166.
2. Run the product report. Pencil has 18 units and revenue 36. Cap has 0 and 0. The top three are Juice, Pencil, and Water Bottle, each with 36.
3. Run the grouped reports. Stationery is 74, Snacks 56, and Gear 36. By day from March 4 to 8: 32, 44, 32, 38, and 20.
4. Try to add three bad sales: ID 1 again, product `P9`, and quantity 0. All fail and the total stays 166. Then add sale `15,2030-03-08,P7,1`. The total is 181, Gear is 51, March 8 is 35, and Cap now has revenue 15. The top three do not change.

## Hints

- A join (combining rows from two tables) can keep products that have no matching sale.
- A missing sum is not the same as 0 until you say so.
- Some databases need a setting turned on before they check links between tables.

## Extra challenge

Prices change. Record each sale's price at the time of sale, raise the price of Juice, and show that old revenue stays the same.
