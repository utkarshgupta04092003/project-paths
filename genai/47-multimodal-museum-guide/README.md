# 47. Multimodal Museum Guide

Build a guide that answers visitors' questions from an exhibit photo, its label and a museum map. Every answer shows which records it used.

**Time:** about 10–14 hours

Before you start, you should know how to send an image and text to a model, ask for named fields, and look up records by ID. You need a local or hosted model that reads images.

## What to build

- Accept a question with a photo, a typed label code, or both. If both inputs are missing or the question is blank, make no model call.
- A label code picks its card in code. With a photo, ask the model which card it shows, or null. If the two pick different exhibits, show `conflict` and give no answer.
- If neither picks an exhibit, ask the visitor for a label code.
- Otherwise ask for `exhibit_id`, `fact_ids` and `answer` (at most 40 words).
- Require the chosen exhibit, fact IDs from its card, and every number in `answer` written in a cited fact. Retry once, then show the card facts without an answer.
- Take the room from the map in code, not from the model. Show the cited facts and map record beside the answer.

## Sample data

Make three 400 × 400 pixel images with white backgrounds: a red circle 200 pixels wide, a blue square 200 pixels wide, and a green triangle 200 pixels wide. Any drawing tool works.

| Fact | Exhibit E1, label L-01 | Fact | Exhibit E2, label L-02 |
| :--- | ---: | :--- | ---: |
| F1 | Name: Red Sun Plate | F5 | Name: Blue Tile |
| F2 | Looks: red circle on white | F6 | Looks: blue square on white |
| F3 | Material: clay | F7 | Material: glass |
| F4 | Year made: 1931 | F8 | Year made: unknown |

| Map record | Room | Holds |
| :--- | ---: | ---: |
| R1 | North Room | E1 |
| R2 | South Room | E2 |

## Build and check

1. Load the records and write the validator. Feed it a made-up reply for E1 that cites F7 and says it was made in 1850. Check that it is rejected.
2. Ask "What is this and where is it?" with the circle. Expect E1, Red Sun Plate, North Room and record R1. With the square, expect E2, Blue Tile, South Room and R2.
3. Ask "What year was it made?" With the circle, expect 1931 citing F4. With the square, the answer says the year is unknown and contains no number.
4. Ask "Where is it?" with the triangle. Expect a request for a label. Add L-02 and expect South Room. Then send the circle with L-02 and expect `conflict` and no answer.

## Hints

- Matching the photo and writing the answer are separate jobs. Test each alone.
- Send the model only the cards it needs. For matching, names and looks are enough.

## Extra challenge

Add a third room and a door list, then let code give the route from one exhibit to another.
