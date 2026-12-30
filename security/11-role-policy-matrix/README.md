# 11. Role Policy Matrix

Build a small review tool for proposed role definitions.

**Time:** about 6–9 hours

Before you start, you should know sets and basic file parsing.

## What to build

- Support only view, edit and publish actions.
- Compare proposed grants with the expected privileges for each role.
- Require a reason for publish.
- Flag unknown actions and repeat grants.
- Print results in role then action order.

## Sample fixture

Expected grants: reader=view; editor=view,edit; release=publish. Protected grant publish requires reason. Proposed grants: reader view/delete; editor view/edit/edit; release publish with blank reason.

## Build and check

1. Validate reader: flag delete as unknown and outside its role; report one finding for that entry.
2. Validate editor: flag one duplicate edit.
3. Validate release: flag publish without a reason.
4. Remove delete and the extra edit and provide approved reason R1: all three definitions validate.

## Hints

- Keep the supported action vocabulary separate from the role policy.

## Extra challenge

Compare two policy versions and highlight newly expanded access.
