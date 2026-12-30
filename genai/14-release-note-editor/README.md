# 14. Release Note Editor

Build a tool that turns tagged software changes into release notes (a list of what is new for users), with a link back to each change. It helps a small team publish clear notes without inventing effects.

**Time:** about 6–9 hours

Before you start, you should know how to filter and group records, ask a language model for named fields, and link one screen or section to another. Any local or hosted model is fine.

## What to build

- Take changes with a unique ID, tag (`feature`, `fix`, or `internal`), title, and details. Reject a repeated ID or unknown tag.
- Leave out `internal` changes. Mark a change with empty details as `needs review`. Send neither kind to the model.
- Ask for `entries`, each with `id` and `summary` (at most 20 words, or null when the text does not say what users will notice). A null summary means `needs review`.
- Require each sent ID exactly once and no others. Any digit number in a summary must appear in that change. Retry once, then mark all sent changes `needs review`.
- Code groups entries under Features and Fixes by tag, and builds each link from the ID. The link shows the original change.
- Approval is blocked until a person writes a summary for, or excludes, every `needs review` change. Editing approved notes returns them to draft.
- If nothing can appear, show "No user-facing changes" without calling the model.

## Sample changes

| ID | Tag | Title | Details |
| :--- | :--- | :--- | :--- |
| CH-101 | fix | Fix print margins | Printed reports no longer cut off the right edge. |
| CH-102 | feature | Add export button | Users can download the task list as a CSV file. |
| CH-103 | internal | Rename helper file | Renamed one source file. No behaviour changed. |
| CH-104 | fix | Update stuff | |
| CH-105 | fix | Misc tweaks | Changed some things. |

## Build and check

1. Generate notes. Only CH-101, CH-102, and CH-105 go to the model. Expect CH-102 under Features and CH-101 under Fixes. CH-104 and CH-105 need review. CH-103 is absent.
2. Follow both entry links. Each must show its own change. Check that no summary adds an effect missing from the details.
3. Try to approve: it must be blocked. Write "Improved how settings are saved." for CH-104 and exclude CH-105. Approve, and check for one feature and two fixes.
4. Feed your validator a made-up reply to the same request that says CH-101 prints "2 times faster" and also includes CH-103. Check that it is rejected for both reasons. Then load only CH-103 and expect "No user-facing changes" with no model call.

## Hints

- Let the model write only the summary. Your code already knows the ID, tag, and link.
- A summary can be short and still claim too much. Compare it with the details.

## Extra challenge

Add a second view for maintainers that lists all changes, including internal ones, with their original details.
