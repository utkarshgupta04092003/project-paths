# 34. Presentation Outline Builder

Build a tool that turns verified notes into a slide outline and shows where evidence is missing. It helps a student prepare a talk without filling gaps with guesses.

**Time:** about 7–10 hours

Before you start, you should know how to store notes with IDs, ask a language model for named fields, and pull numbers out of text to compare them. Any local or hosted model is fine.

## What to build

- Accept up to 10 notes and up to 6 slide topics. Make one slide per topic, in the given order. Reject a repeated topic. With no notes or no topics, ask for them without calling the model.
- Ask for `slides`, each with `topic`, `status` (`supported` or `missing`), `title` (at most 6 words), `points`, and `speaker_notes` (at most 50 words or null).
- A supported slide has 1–3 points, each with `text` and at least one `note_ids` entry. A missing slide has no points and null speaker notes, and shows "Missing evidence".
- Check that every topic appears once and every note ID exists. A number in a point must appear in a note it cites. Numbers in a title or speaker notes must appear in a note cited on that slide.
- When a note is edited or removed, mark slides that cite it `out of date` until regenerated.
- If a reply fails a check, retry once, then keep the previous outline and show an error.

## Sample notes

| ID | Note |
| :--- | :--- |
| R1 | The Green Loop recycling pilot started on 3 March 2025 at Maple School. |
| R2 | The pilot has 6 sorting bins, in the canteen and the library. |
| R3 | In the first month, students collected 120 kg of paper. |

First topics: `Start of the pilot`, `Where the bins are`, `Results so far`. Later topic: `Total cost`.

## Build and check

1. Draft the first three slides. All should be `supported`, citing R1, R2, and R3 respectively. Check that 120 appears only on a slide citing R3.
2. Add `Total cost` and draft again. The fourth slide is `missing`, with no amount anywhere.
3. Remove R3. The results slide shows `out of date`. Regenerate: it should be `missing`, and 120 should appear nowhere. The first two stay `supported`, and cost stays `missing`.
4. With R1 and R2 only, feed your validator a made-up reply saying the pilot cost 500 points and citing R2, then one citing R3. Check that both are rejected.

## Hints

- Send only the current notes. An old outline in the request can bring a removed fact back.
- A number check cannot catch every claim. Read each point beside its cited note.

## Extra challenge

Let a person lock a slide and regenerate only the others. A locked slide whose note changes should still show `out of date`.
