# 10. Museum Label Writer

Build a tool that drafts exhibit labels for younger readers and adults from the same verified facts. It helps museum volunteers write clear labels without adding made-up history.

**Time:** about 5–8 hours

Before you start, you should know how to give a language model a small set of facts, ask for named fields, and check text for word counts and numbers. You should also be ready to compare each label with its source by hand. Any local or hosted model is fine.

## What to build

- Accept one fact card. Make a `younger` label (at most 40 words, about age 8) and an `adult` label (at most 80 words).
- For each label, ask for `text`, `year` (number or null), `maker` (name or null), and `fact_ids` (the card lines used).
- Check in code that both labels exist and meet their limits. Fact IDs must exist. `year` and `maker` must match the card, with null for unknown values.
- Every number written with digits in `text` must appear on the card. A known year must appear in both labels. When the year or maker is unknown, the label may say so or leave it out, but never guess.
- If the card has no object name, ask for it before calling the model. If a reply fails a check, retry once, then show an error and no label. Mark passing labels as drafts for a person to review.

## Sample fact cards

**Card A: Clay Bowl**

| ID | Fact |
| :--- | :--- |
| A1 | Object: bowl |
| A2 | Material: fired clay |
| A3 | Year made: 1912 |
| A4 | Width: 24 cm |
| A5 | Use: serving food |
| A6 | Maker: unknown |

**Card B: Hand Bell**

| ID | Fact |
| :--- | :--- |
| B1 | Object: hand bell |
| B2 | Material: brass |
| B3 | Year made: unknown |
| B4 | Height: 18 cm |
| B5 | Use: calling students to class |
| B6 | Maker: R. Okoro |

## Build and check

1. Generate both labels for Card A. Check that each includes 1912 and names no maker. Both `maker` fields must be null.
2. Generate labels for Card B. Check that both `year` fields are null and no year appears. Any named maker must be R. Okoro.
3. Remove line A3 from Card A and generate again. The year is now not in the source. Check that 1912 is gone, both `year` fields are null, and no other date appears.
4. Feed your validator a made-up label for the original Card A: "Ana made this bowl in 1850," with `year: 1850` and `maker: "Ana"`. Check that it is rejected.

## Hints

- Start each request fresh so an old label cannot supply a removed fact.
- Code can catch a wrong number, but not every invented claim. Read for words such as "ancient" or "royal".

## Extra challenge

Add a one-sentence map legend version and check it against the same card.
