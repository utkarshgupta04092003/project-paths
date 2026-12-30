# 48. Spreadsheet Report Pipeline

Build a tool where a model chooses calculations, your code runs them, and the model drafts a report from the results. It helps a shop manager get a short report with traceable numbers.

**Time:** about 9–13 hours

Before you start, you should know how to read a small table, group and add values, and ask a language model for named fields. Any local or hosted model is fine.

## What to build

- Load a sheet with `shift`, `item` and `units`. Units must be whole numbers, zero or more. Name any blank or bad row and stop. An empty sheet makes no model call.
- From a plain request, ask for `supported` (true or false) and `steps`. Each step has `op` (`total` or `total_by`), `column`, and `group_by` (a column name or null).
- Allow only `units` as `column`. `total_by` needs `group_by` of `shift` or `item`, and `total` needs null. Reject a bad plan before running anything. If `supported` is false, `steps` is empty and you say why no report is possible.
- Run the steps in code and give each result an ID. Show the rows behind it.
- Ask for report `sentences`, each with `text` and `result_ids`. Every number must be in digits and appear in a cited result. Every result must be cited at least once.
- Retry a failed model reply once, then show the calculated results without prose.
- Save the sheet copy, plan, results and report together. Later sheet edits do not change saved reports.

## Sample sheet

| row | shift | item | units |
| :--- | ---: | ---: | ---: |
| 1 | morning | bun | 12 |
| 2 | morning | tea | 18 |
| 3 | evening | bun | 20 |

Request: "Report total units and units by shift."

## Build and check

1. Without a model, run a `total` step (R1) and a `total_by` shift step (R2). R1 is 50 from rows 1–3. R2 is morning 30 from rows 1–2 and evening 20 from row 3.
2. Ask the model for a plan from the request. It needs both steps. Feed the validator a made-up plan that totals a `price` column. Check that it is rejected. Then request "Report total profit." The sheet has no profit data, so expect no report.
3. Draft the report for the first request. Check numbers and citations. Feed the validator a made-up sentence "The morning shift sold 32 units." citing R2. Check that it is rejected.
4. Add row 4: evening, tea, blank units. Expect an error naming row 4. Set it to 5 and run again: total 55, morning 30, evening 25. Restart and check that the first saved report still says 50.

## Hints

- The model never needs to add. Give it finished results.
- A correct number can still be attached to the wrong shift. Read the draft, or check names against results too.

## Extra challenge

Regenerate the wording of a saved report from its calculation record, without rereading the sheet.
