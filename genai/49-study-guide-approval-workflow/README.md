# 49. Study Guide Approval Workflow

Build a workflow that drafts a study guide, has a teacher review it and publishes the approved version. Students can trust that each section was checked against a reading.

**Time:** about 11–15 hours

Before you start, you should know how to ask a language model for named fields, store versions and statuses, and record a history of actions. Any local or hosted model is fine.

## What to build

- Draft one section per reading. Ask for `heading`, `text` (at most 40 words), `reading_id` and `quote`.
- Require an existing reading, a quote copied from it, and no number in `text` that the reading lacks. Retry once, then show an error and save no section.
- Each section is `waiting`, `changes_requested` or `approved`. Only the teacher changes this, and a change request needs a note. Any edit returns the section to `waiting`.
- The teacher may add a topic. If no reading covers it, the reply has null `reading_id` and `quote`. Show it as `missing_evidence`. It cannot be approved, only removed.
- Publish only when every section is approved. Otherwise name the blocking sections.
- Each publication is a fixed, numbered copy. Students see the latest one while a new draft is edited. Publishing an unchanged draft creates no version.
- Log every action with its time, and keep all data after a restart.

## Sample readings

| ID | Reading |
| :--- | :--- |
| RD1 | Evaporation: the sun heats water, and some of it turns into vapour, a gas. |
| RD2 | Condensation: vapour cools high in the air and forms tiny drops that make clouds. |
| RD3 | Precipitation: drops join, grow heavy, and fall as rain or snow. |

Teacher: Ms. Rao (made up). Extra topic: groundwater.

## Build and check

1. Draft three sections, S1–S3, citing RD1–RD3. All are `waiting` and publishing is refused. Feed the validator a made-up S1 citing RD1 with the quote "the moon heats water". Check that it is rejected.
2. Approve S1 and S2. On S3 request changes with the note "Mention snow." Publishing is refused and names S3. Set S3 text to "Drops join and grow heavy. They fall as rain or snow." It returns to `waiting`. Approve it and publish version 1.
3. Set S1 text to "The sun warms water. Some becomes vapour." Publishing is refused and students still see version 1. Approve S1 and publish version 2. Version 1 stays in the history.
4. Add "groundwater". Expect `missing_evidence` and refused publishing. Remove it and publish: no version 3 appears. Restart and check that students see version 2 and the history still shows the change note.

## Hints

- Store review status as data your code controls, never as model text.
- Copy the content at publication. A pointer to the draft would change under the reader.

## Extra challenge

When a reading is edited, show which published sections quote text that is no longer there.
