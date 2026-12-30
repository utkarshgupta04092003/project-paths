# 09. Lecture Transcript Chapter Maker

Build a tool that splits a lecture transcript (the written record of what was said) into titled chapters. It helps students jump to the part they want to review.

**Time:** about 5–8 hours

Before you start, you should know how to read timestamped text into records, ask a language model for named fields, and look up a record by its ID. Choose any local or hosted model. You do not need to turn audio into text.

## What to build

- Accept numbered transcript sections with start times, the total length, and the number of chapters wanted.
- Ask for `chapters`, each with a `title` (at most 8 words) and a `start_section` ID. The model does not write times. Your code looks them up.
- Check the chapter count, that each ID exists, and that IDs are in order with no repeats. The first chapter must start at the first section.
- Show each title with its time. Selecting it jumps to that place in the transcript or a media player.
- Let the student search for a topic. The model returns one section ID or `not_covered`. Check the answer is one of those.
- If a model reply fails a check, retry once, then show the plain transcript with an error. If a section has no start time, ask for it instead of guessing.

## Sample transcript

Total length: 10:00. Chapters wanted: 3.

| ID | Start | Words spoken |
| :--- | ---: | :--- |
| S1 | 0:00 | Welcome. Today we will learn how water moves through a plant. |
| S2 | 1:30 | First, two words. Roots take in water, and the stem carries it up. |
| S3 | 3:00 | Now watch. I am putting a fresh celery stalk into a glass of red water. |
| S4 | 5:00 | I set up another glass an hour ago. Look, its leaves have red lines. |
| S5 | 7:00 | That ends the demonstration. What questions do you have? |
| S6 | 8:30 | A student asked about white flowers. Yes, their petals would slowly change color too. |

## Build and check

1. Load the sample and generate three chapters. Check for starts at S1, S3, and S5, shown as 0:00, 3:00, and 7:00. The titles should fit an introduction, a demonstration, and questions.
2. Select each chapter. Check that it lands on the matching section and that no title adds a topic the lecture did not cover.
3. Search for "celery" and expect S3. Search for "homework" and expect `not_covered`, with no jump.
4. Feed your validator a made-up reply that starts a chapter at S9, then one that uses S3 twice. Check that both are rejected and no invented time appears.

## Hints

- A chapter ends where the next one begins. The last one ends at the total length.
- Keep times in one unit, such as seconds, and format them only for display.

## Extra challenge

Accept a transcript file in a common subtitle format and group its short lines into sections before making chapters.
