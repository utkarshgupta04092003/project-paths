# 56. Public Data Publication Hub

Build a hub where changes to a dataset are reviewed and published as downloadable versions. It helps people who reuse the data see what changed and trust older downloads.

**Time:** about 30–40 hours

Before you start, you should know how to upload and check CSV files (comma-separated text), compare records by ID, and check user roles.

## What to build

- An editor uploads a CSV with exactly the columns `park_id,name,area_ha,status`. IDs are required and unique, names required, area a number above zero, and status Open or Closed.
- Reject a bad file with the line number (header is line 1) and reason. Keep the current draft and public versions.
- Compare with the latest public version by ID. Show added, removed, changed, and unchanged rows. Row order and number spelling (2.5 or 2.50) are not changes. Reject a file with no changes.
- A valid upload replaces the draft and clears its approval. A reviewer approves one exact draft; an approval of a replaced draft is rejected.
- The editor publishes the approved draft as the next version, leaving no draft. Published files never change.
- Without signing in, people see each version's date and change counts, and download its exact file. The server enforces all rules; data survives restarts.

Use simple test accounts: Ed (editor) and Rosa (reviewer). Ed can set a demo date for publications.

## Sample files

Each file also begins with the header line.

| File A | File B |
| :--- | :--- |
| `P1,Alder Park,2.5,Open` | `P1,Alder Park,2.5,Open` |
| `P2,Birch Green,1.0,Open` | `P2,Birch Green,1.2,Open` |
| `P3,Cedar Field,4.0,Closed` | `P3,Cedar Field,4.0,Open` |
| `P4,Dune Garden,0.8,Open` | `P5,Elm Square,0.5,Closed` |

## Build and check

Give each person their own browser session (a window with a separate sign-in).

1. On demo date 2027-05-01, Ed uploads A, Rosa approves, and Ed publishes. Version 1 reports four added rows. A signed-out visitor downloads A unchanged.
2. Set 2027-05-08 and upload B. Review shows 1 added (P5), 1 removed (P4), 2 changed (P2 area, P3 status), and 1 unchanged. The public still has only version 1. With Rosa's page open, Ed uploads B again with P5's area 0.6. Rosa's old approval is rejected. From Ed's session, send an approval straight to the server (skipping the page): rejected. Rosa reloads and approves; Ed publishes version 2.
3. Upload B with `area_ha` renamed to `hectares`: rejected at line 1. Upload a header, A's P1 and P2 rows, then P1 again: rejected at line 4. Version 2 still downloads.
4. Upload version 2's rows in reverse order, writing 2.50 for P1: rejected as unchanged. From Ed's session, send a publish request straight to the server with no approved draft. No version 3 appears. Restart: versions 1 and 2 remain downloadable, dated 05-01 and 05-08.

## Hints

- Tie each approval to an ID for one uploaded file.
- Keep the original bytes separate from the parsed rows used for comparison.

## Extra challenge

Let visitors compare any two published versions, not only neighbors.
