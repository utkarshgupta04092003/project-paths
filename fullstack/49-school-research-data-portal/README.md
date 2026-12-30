# 49. School Research Data Portal

Build a portal where school teams share made-up datasets and control who can download them. It helps researchers find data and record access decisions.

**Time:** about 38–50 hours

Before you start, you should know how to upload and check files, link users to teams, and protect downloads on a server.

## What to build

- A team member uploads a CSV file (comma-separated table) with a title, description, **Open** or **Restricted** label, and a description for every column.
- Reject files with no data rows or rows with the wrong number of values. The sample needs no quoted values.
- Later uploads create new numbered versions; old ones remain. Signed-in users see details, columns, and row counts, but not file rows on the details page.
- Any signed-in user can download Open data. Restricted data is limited to the owning team and approved teams.
- A team member can request access for their team with a reason. Only one request can be Pending per team and dataset.
- An owning-team member can approve or decline with a reason, or later revoke approval (take it away). Approval covers all versions. History records who did what and when.
- The server enforces access on every download, even through an old link. Simultaneous decisions create only one. Data survives a restart.

Use test accounts: Asha (Team Fern), Ben and Chen (Team Kite), and Dina (no team).

## Sample datasets

Save each block as a CSV file.

`seed-growth.csv`, Fern, Open:
```
plant,day,height_cm
P1,7,3
P2,7,4
```
`pond-temps.csv`, Fern, Restricted:
```
reading,pond,temp_c
1,North,11
2,South,13
```
`reading-times.csv`, Kite, Open:
```
reader_code,minutes
R1,12
R2,15
```

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. Upload all three. A missing column description is refused, as is a pond file with the row `3,North`. Ben sees pond version 1 with 2 rows, but cannot download it.
2. From Ben's session, request the pond file straight from the server (skipping the page). It is refused. Ben requests access; a second Pending request is refused. His direct approval request is also refused.
3. In two sessions as Asha, approve at once. History has one approval. Ben and Chen can download; Dina cannot. Asha adds version 2 with all rows plus `3,North,12`. Chen sees versions 1 and 2, with 2 and 3 rows.
4. Asha revokes Kite's access. Ben's old links for both versions are refused. He requests again, and Asha declines. Restart: history shows requested, approved, revoked, requested, declined. Dina can still download seed growth.

## Hints

- Separate the facts about a file from the decisions about access.
- A hard-to-guess web address is not permission.

## Extra challenge

Give approvals an end date, controlled by a test clock.
