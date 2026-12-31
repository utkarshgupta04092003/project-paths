# 09. Sales Data Warehouse

Build a warehouse (a database shaped for reporting) that remembers how products and stores looked when each sale happened. It helps managers compare months without history silently changing.

**Time:** about 20–28 hours

Before you start, you should know how to design linked tables, load data repeatably, and write grouped queries with date ranges.

## What to build

- A star schema: one fact table with a row per sales line, linked to date, product, and store dimensions (descriptive tables).
- A product or store change adds a new version from its `from` date; old versions stay. A sale uses the version valid on its date.
- Revenue is quantity times unit price. Cost is quantity times the version's cost. Profit is revenue minus cost.
- A return has negative quantity and names its original line. It counts in the return's month, but uses the original's price, cost, category, and region. Refuse a return beyond the quantity not yet returned.
- A sale of an unknown product is kept as category `Unknown`, with no profit. It is fixed when the product arrives later.
- Reports show revenue and known profit by month, category, and region, "as sold". Revenue can also be grouped by the newest category or region.
- Reloading the same files changes nothing.

## Sample data

Dates are in 2030. Money is in cents.

```text
products: id,name,category,cost,from
P1,Kettle,Kitchen,1200,01-01
P2,Lamp,Home,800,01-01
P3,Mug,Kitchen,200,01-01
P1,Kettle,Appliances,1300,02-01
P2,Lamp,Home,900,03-01

stores: id,name,region,from
S1,Harbor,North,01-01
S2,Hilltop,South,01-01
S1,Harbor,West,03-01

sales: line,date,store,product,qty,price,returns_line
1,01-10,S1,P1,2,2000,
2,01-15,S2,P2,1,1500,
3,01-31,S1,P3,4,500,
4,02-01,S1,P1,1,2000,
5,02-14,S2,P3,6,500,
6,02-20,S2,P4,3,700,
7,03-01,S1,P2,2,1500,
8,03-05,S2,P1,1,2200,
9,03-09,S1,P3,-1,500,3
10,03-12,S1,P1,-1,2000,1
```

## Build and check

1. Load twice. Expect 10 fact rows, 5 product versions plus any Unknown entry, and 3 store versions.
2. Check months January to March. Revenue: 7500, 7100, 2700, total 17300. Known profit: 3500, 2500, 1000, total 7000.
3. Check as-sold revenue. Kitchen 6500, Home 4500, Appliances 4200, Unknown 2100. North 5500, South 8800, West 3000. By newest category: Appliances 6200, Kitchen 4500, Home 4500, Unknown 2100. By newest region: West 8500, South 8800.
4. Add `11,03-15,S1,P1,-5,2000,4`; it is refused. Then add product `P4,Tray,Kitchen,300,01-01` and reload. Kitchen revenue is 8600, Unknown is gone, February profit is 3700, and total profit 8200.

## Hints

- Give every dimension version its own key, separate from the business ID.
- Decide what one fact row means before adding columns.
- Draw the date ranges for P1 and check both sides of February 1.

## Extra challenge

Accept a backdated change that splits an existing version, and repair affected facts.
