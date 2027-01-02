# Data & SQL

These projects turn raw rows into answers you can trust: clean them, store them, query them, and watch them. They suit anyone who can write a little code and wants to work with data. After them you can design tables, write reporting queries, build loads that survive bad input, and protect history and private rows.

## Before you start

Know how to run a program, read and write text files, and use a terminal. SQL basics help, and the first project is a good place to practise them.

Install a SQL database, a tool for running queries against it, a text editor, and any programming language. Project 10 also needs a simple web page. Project 21 needs PostgreSQL with several connections open at once, project 22 needs a free tool that reads and writes Parquet files, such as DuckDB or PyArrow, and project 32 needs a database with row-level security, such as PostgreSQL.

## Projects

| Project | What you'll practice | Time |
| :--- | :--- | ---: |
| [01. School Store Sales Report](01-school-store-sales-report/) | Tables, joins, totals | 4–6 hours |
| [02. Messy Contact List Cleaner](02-messy-contact-list-cleaner/) | Cleaning text, merging repeats | 6–9 hours |
| [03. Library Loans Database](03-library-loans-database/) | Table design, rules, transactions | 8–12 hours |
| [04. Monthly Report from Messy Files](04-monthly-report-from-messy-files/) | Mixed formats, rejected rows | 9–13 hours |
| [05. Attendance Trend Analyzer](05-attendance-trend-analyzer/) | Window functions, streaks, corrections | 10–14 hours |
| [06. Customer Return Report](06-customer-return-report/) | Cohorts, repeat buying, date arithmetic | 11–15 hours |
| [07. Slow Query Clinic](07-slow-query-clinic/) | Query plans, indexes, rows read | 14–20 hours |
| [08. Daily Data Pipeline](08-daily-data-pipeline/) | Safe reruns, late and broken files | 16–22 hours |
| [09. Sales Data Warehouse](09-sales-data-warehouse/) | Star schema, history, returns | 20–28 hours |
| [10. Data Quality Monitor](10-data-quality-monitor/) | Rules, blocking, alerts | 28–40 hours |
| [11. Survey Pivot Report](11-survey-pivot-report/) | Pivot tables, changed answers | 6–9 hours |
| [12. Family Tree Queries](12-family-tree-queries/) | Recursive queries, routes, cycles | 8–12 hours |
| [13. Hotel Gap Finder](13-hotel-gap-finder/) | Date ranges, overlaps, free periods | 9–13 hours |
| [14. JSON Event Unpacker](14-json-event-unpacker/) | Nested JSON, types, versions | 9–13 hours |
| [15. Website Session Builder](15-website-session-builder/) | Grouping events into visits | 9–13 hours |
| [16. Enrollment Sheet Normalizer](16-enrollment-sheet-normalizer/) | Splitting tables, finding contradictions | 10–14 hours |
| [17. Checkout Funnel Report](17-checkout-funnel-report/) | Ordered steps, time limits, rates | 10–14 hours |
| [18. Stock Cost by Receipt Age](18-stock-cost-by-receipt-age/) | Oldest-first costing, returns | 12–17 hours |
| [19. Price Change Audit](19-price-change-audit/) | Triggers, protected history | 10–15 hours |
| [20. Experiment Assignment Report](20-experiment-assignment-report/) | A/B test rules and rates | 10–15 hours |
| [21. Transaction Isolation Lab](21-transaction-isolation-lab/) | Isolation levels, locks, retries | 12–18 hours |
| [22. Columnar Analytics Lab](22-columnar-analytics-lab/) | Parquet files, partitions, skipping data | 10–16 hours |
| [23. Missing Submission Finder](23-missing-submission-finder/) | Anti-joins, blanks, repeats | 6–9 hours |
| [24. Name Sorting and Matching Lab](24-name-sorting-and-matching-lab/) | Collation, accents, grouping | 7–10 hours |
| [25. Wait-Time Percentile Report](25-wait-time-percentile-report/) | Percentiles, empty groups | 6–9 hours |
| [26. Business Day Deadline Report](26-business-day-deadline-report/) | Calendar tables, holidays | 9–13 hours |
| [27. Doubled Total Repair Clinic](27-doubled-total-repair-clinic/) | Join cardinality, totals before joins | 6–9 hours |
| [28. Skills Match Report](28-skills-match-report/) | Relational division | 8–11 hours |
| [29. Cricket Points Table](29-cricket-points-table/) | Multi-stage ranking, tie rules | 10–14 hours |
| [30. Fair Group Sample](30-fair-group-sample/) | Repeatable sampling per group | 7–10 hours |
| [31. Price History as Known Then](31-price-history-as-known-then/) | Two timelines, corrections | 12–17 hours |
| [32. Tenant Row Rules](32-tenant-row-rules/) | Row-level access inside the database | 14–20 hours |

## Suggested order

Start with 01, then go in order, since later projects reuse earlier skills. If time is short, do 01, 03, and 08 for table design and safe loading, or 01, 05, and 07 for querying.

Projects 11 to 22 each add one more skill and can be picked on their own. For query practice, try 11, 12, 13, 15 and 17. For data modelling and loading, try 14, 16 and 18. For databases used by real applications, do 19 and then 21. For analysis and file layout, try 20 and 22.

Projects 23 to 32 can also be picked on their own. For more query practice, do 23, 25, 26, 28 and 29. For trusting a report, try 24, 27 and 30. For databases behind real applications, do 31 and then 32.

[See all categories](../README.md)
