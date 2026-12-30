# 56. Multi-Region Catalog Simulator

Build two copies of a product catalog that accept edits separately and exchange them later. It helps a shop with two sites keep working when the connection between them fails.

**Time:** about 14–20 hours

Before you start, you should know how to run two servers with separate storage, send data between them, and why computer clocks can disagree.

## What to build

- Run regions `east` and `west`. `PUT /products/{id}` takes `name` (not blank) and `stockLabel` (`in_stock`, `low`, or `out`). Return `201` for a product new to that region, else `200`, with both fields, `version`, and `region`. Invalid input gets `400`. `GET /products/{id}` returns `200` or `404`.
- A local edit's `version` is the region's current version of that product plus 1, starting at 1. Its `region` is where it was made. It also gets a unique `changeId` and waits to be sent.
- `POST /sync` sends waiting changes, oldest first, to the other region and returns `200` with `sent`. `PUT /admin/link` takes `up` (true or false). While down, `sync` returns `503` and keeps them. The link is up after restart.
- `POST /changes` receives one change and returns `200` with `result`. A seen `changeId` is `duplicate`. Otherwise the higher version is `applied` and the lower is `ignored`. On a tie, `west` beats `east`. The whole product wins, not single fields.
- `GET /products/{id}/history` returns `200` with every local or received change once, including its full data and `applied` or `ignored`.
- Keep products, history, and waiting changes after a restart. Received changes are not sent back.

## Sample edits

Product ID is `cup`.

| Step | Region | Name | Stock label |
| :--- | ---: | ---: | ---: |
| 1 | east | Blue cup | in_stock |
| 1 | east | Blue cup | low |
| 2 | east | Sky cup | low |
| 2 | west | Navy cup | low |
| 4 | east | Cup A, then Cup B | low |
| 4 | west | Cup C | low |

## Build and check

1. Share edits. Create the cup in East; West returns `404`. Sync East: `sent` is 1. Edit the label and sync again. West shows `low`, version 2, `east`.
2. Settle a conflict. Turn East's link down; its sync returns `503`. Make both step 2 edits. Turn it up and sync both. Each shows Navy cup, version 3, `west`.
3. Replay old data. Post East's version 2 change to West again: `duplicate`. Post a new `changeId` with version 1 from `east`: `ignored`. West's history has 5 entries: 3 applied, 2 ignored. East has 4, all applied.
4. Survive restart. Turn both links down and make the step 4 edits. Restart both. Sync West (`sent` 1), then East (`sent` 2). Both show Cup B, version 5, `east`. Edit West to Cup D and sync: East shows version 6, `west`.

## Hints

- Save an edit and its waiting change together.
- What happens if the reply is lost after the other region saved a change?
- The rule must give the same winner in any arrival order.

## Extra challenge

Merge edits to different fields, so a new name and a new stock label can both survive.
