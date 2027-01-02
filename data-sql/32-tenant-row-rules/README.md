# 32. Tenant Row Rules

Build a booking database shared by several clubs, where the database itself stops one club from seeing or changing another's rows. It protects the clubs even when the application has a bug.

**Time:** about 14–20 hours

Before you start, you should know constraints, roles (database accounts) and transactions. Use a free database with **row-level security** (rules that filter rows per request), such as PostgreSQL.

## What to build

- A **tenant** is one club. Load as the table owner. The application uses another account, with no right to skip the rules.
- The application sets user and tenant for each transaction. They must not remain for the next one.
- If either is unset, or the pair is not in the users table, no rows are visible and writes fail or change nothing.
- Everyone in a tenant can read its bookings.
- A member may add and update only their own bookings, and may update one only while it is `draft`.
- A manager may add and update any booking in the tenant. Only a manager may delete, and only a `draft`.
- No booking may move to another tenant.
- Comments can be read and added only inside the current tenant.
- A comment must have the same tenant as its booking. A constraint must enforce this.

## Sample data

Files: [users.csv](users.csv), [bookings.csv](bookings.csv), [comments.csv](comments.csv). Sam belongs to two clubs with different roles.

## Build and check

Write these as a script. Load and create the view as the table owner; do every check in steps 2 to 4 through the application account.

1. Load. Comments 1–3 succeed and comment 4 is rejected.
2. Read. Ana in A sees 5 bookings with 12 hours. Sam in B sees 4 with 11 hours. Ana in B, and no settings, see 0, also on a connection just used as A.
3. Write, in order, all in tenant A, each in its own transaction. As Ana: retitle booking 3 (0 rows); add booking 11 for tenant B, owner Ana (error); add booking 12, owner Ben (error); set booking 1 to 3 hours (1 row); change booking 2 or 5 (0 rows each); move booking 1 to B (error); make booking 1 `final` (1 row), then set its hours to 9 (0 rows); comment on booking 3 (error). As Amy: set booking 5 to 5 hours (1 row). As Sam: delete booking 9 (0 rows). As Amy: delete booking 2 (0 rows), then 9 (1 row).
4. As Ana in A, totals are now 4 bookings and 12 hours. Add a view giving count and hours per tenant. Through the application account it must show only A. Build it the naive way first and record whether other clubs appear. Fix it so they do not.

## Hints

- Rules for reading and rules for writing are checked separately. An update needs both the old row and the new row checked.
- In many databases, a view runs with its creator's rights.
- Table owners and administrators often skip row rules. Do not test with them.

## Extra challenge

Add an audit table that the application can add to but never read or change, filled by a trigger (code the database runs when rows change).
