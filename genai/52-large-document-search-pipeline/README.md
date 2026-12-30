# 52. Large Document Search Pipeline

Build a search pipeline for a changing set of 500 notices. It helps a site office keep answers current and see whether an update made search better or worse.

**Time:** about 10–15 hours

Before you start, you should know how to create embeddings (number lists that capture meaning), store and search them, and resume a half-finished job. Any local or hosted models are fine.

## What to build

- Index each document with its ID and version. Keep one current entry per ID. Skip a version that is not newer than the stored one.
- Save progress after each document, so a restarted job continues instead of starting over. Deleting a document removes its entry.
- Search by meaning, but first rank any document containing the query's colour, topic, and place.
- Give the top three to a model. Ask for `pass_number` (number or null) and `doc_id` (or null).
- Accept a number only if the cited document is in the top three, contains the number, and matches the colour, topic, and place. Otherwise show `not_found`.
- Report `hit@1` and `hit@3`: the share of queries whose expected document ranks first, or in the top three.

## Sample data

Generate D001 to D500. For number `n`, let `i = n - 1`:

- topic: item `i mod 10` of bicycle, locker, printer, parking, garden, library, kitchen, music, visitor, recycling
- place: item `floor(i / 10) mod 10` of North Hall, South Hall, East Hall, West Hall, Annex, Pavilion, Studio, Depot, Tower, Lodge
- colour: item `floor(i / 100)` of Red, Blue, Green, Gold, Silver

Lists start at item 0. Text: `The {colour} {topic} rule for {place}. Show pass number {1000 + n} at the desk.` All start at version 1.

Queries Q1 to Q10 use D001 to D010: "What is the pass number for the Red {topic} rule for North Hall?" Q1 expects D001 and 1001, Q2 expects D002 and 1002, and so on.

## Build and check

1. Start indexing and force a stop after 200 documents. Resume. Expect 500 entries, no duplicates, and at most 301 embeddings made after resuming.
2. Run all queries. Each expected document must rank first with its number. Ask about the "Purple locker rule for North Hall" and expect `not_found`.
3. Send version 2 of D001 to D005 with pass numbers 2001 to 2005. Send the batch twice. Expect 500 entries, five new embeddings in total, and Q1 to Q5 answering 2001 to 2005 from version 2. Delete D010: expect 499 entries and `not_found` for Q10.
4. Score these made-up ranks of the expected document for Q1 to Q10: 1, 1, 2, 1, missing, 1, 3, 1, 1, 1. Expect `hit@1` 7/10 and `hit@3` 9/10. Then feed your validator an answer of 9999 citing D006 and check that it is rejected.

## Hints

- A document ID says which notice it is. A version says which text is current.
- Keep the query set fixed between runs, and record changed expectations openly.

## Extra challenge

Turn off the colour, topic, and place rule. Compare `hit@1` and indexing time at 100 and 500 documents.
