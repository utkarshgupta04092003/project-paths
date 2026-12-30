# 20. Story Continuity Editor

Build a tool that finds places where a story uses an item after it was lost, and cites both scenes. It helps writers catch mistakes before readers do.

**Time:** about 8–11 hours

Before you start, you should know how to ask a language model for lists of records, sort them, and track how a value changes over time. Any local or hosted model is fine.

## What to build

- Accept scenes with unique IDs and story positions, which the writer can change. Skip blank scenes.
- For each scene, ask for `people` and `items` (names), plus `events`. Each event has `item`, `event` (`gained`, `lost`, or `used`), and `quote`. Finding an item counts as `gained`.
- Each event's item must be in that reply's `items`, and its quote must appear exactly in the scene. Retry once, then mark the scene unchecked.
- Code follows events by story position, then quote position within a scene. Treat names that differ only in capitals as one.
- `lost` makes an item lost, and `gained` clears that. `used` while lost is a conflict, shown with both quotes, scene IDs, and positions.
- The writer can mark a conflict "intended". Keep scenes and that choice after a restart. Changing the text of either cited scene removes the choice; moving a scene does not.

## Sample scenes

| ID | Position | Text |
| :--- | ---: | :--- |
| S1 | 1 | Nia dropped the silver key into the river. It sank, and she could not find it. |
| S2 | 2 | At home, Nia told Theo that the silver key was gone. Theo filled the kettle. |
| S3 | 3 | At midnight, Nia used the silver key to open the attic door. |

Add this later, between S2 and S3:

**S4:** Nia returned to the river and found the silver key in the mud.

## Build and check

1. Read S1–S3. Check that Nia, Theo, and the silver key are found. Expect a `lost` event in S1 and a `used` event in S3.
2. Check for exactly one conflict: the silver key, citing S1 (position 1) and S3 (position 3). Mark it intended, restart, and check that the mark remains.
3. Add S4 at position 3 and move S3 to 4. S4 has a `gained` event, and the conflict disappears. Move S3 back to 3 and S4 to 4. The conflict returns, still marked intended.
4. Feed your validator a made-up reply for S2 with the quote "Theo found the silver key", and one whose event names an item missing from `items`. Reject both. Add a blank scene and check that no model call is made.

## Hints

- Talking about a key is not using it. Show your model that difference.
- Save events per scene. Then moving a scene needs no new model call.
- Models may write "key" and "silver key". Give each request the item names already found.

## Extra challenge

Add a timeline for each character, showing the scenes and places where they appear.
