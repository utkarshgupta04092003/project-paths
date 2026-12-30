# 02. Campus Lost and Found

Build a site where a campus help desk can post lost or found items and mark reports as resolved.

**Time:** about 8–10 hours

Before you start, you should know how to send data from a web form to a backend and save records on the server.

## What to build

- Add a report with a title, category, location, date, and type. The type is Lost or Found.
- Show reports with the latest date first. New reports start as Open.
- Let the user filter by type, category, and status. Use all selected filters together.
- Let the help desk mark a report as Resolved. Keep reports and status changes after a reload or server restart.
- Check required fields on the server. If saving fails, show a message next to the form and keep the user's entry. Use made-up item details for the demo.

## Sample reports

| Title | Type | Category | Location | Date |
| --- | --- | --- | --- | --- |
| Blue umbrella | Found | Accessories | Library | 2026-06-10 |
| Pencil case | Lost | Stationery | Lab 2 | 2026-06-09 |
| Green notebook | Found | Stationery | Cafeteria | 2026-06-08 |

## Build and check

1. Add the three reports and reload. Check that Blue umbrella appears first and all three are Open.
2. Choose Found and Stationery. Check that only Green notebook appears.
3. Resolve Green notebook. Check that it disappears from the Open view and appears in Resolved. Restart the server and check again.
4. Try adding a report without a location. Check that the error explains what to add and keeps the other fields.

## Hints

- Start by connecting one form to one saved report. Add filters once listing and saving work.
- Use the saved report ID when changing its status.

## Extra challenge

Add a report details page with a link that opens the same report directly.
