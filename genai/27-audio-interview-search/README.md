# 27. Audio Interview Search

Build a search tool that answers questions about a recorded interview and plays the part that supports the answer. It helps a writer find a remark without replaying everything.

**Time:** about 8–12 hours

Before you start, you should know how to record or make an audio file, play a chosen time range, and check a language model's named fields. Any local or hosted model is fine. Speech-to-text is optional because you may type the transcript.

## What to build

- Load an audio file and a transcript of segments (short timed pieces), each with an ID, start, end, and text. Reject a transcript if an end is not after its start, segments overlap, or times pass the audio's length.
- For each question, ask for `found`, `segment_id`, `quote`, and `answer` (at most 30 words).
- A found reply needs a real ID and a quote copied exactly from that segment. If nothing is found, the ID and quote are null.
- The model never supplies times. Your code looks them up, shows the range, and plays only that part.
- If a reply fails a check, retry once, then show the transcript with an error. Ignore blank questions.

## Sample interview

Make a 1:30 recording. Read each line starting at its start time and finish before its end time. You may instead join spoken or computer-made clips with silence. The names are made up.

| ID | Start | End | Spoken words |
| :--- | ---: | ---: | :--- |
| T1 | 0:00 | 0:20 | Today I am talking with Dara Quill about the Fernbank garden. |
| T2 | 0:20 | 0:35 | The garden opens for spring on the first Saturday in April. |
| T3 | 0:35 | 0:50 | We have twelve raised beds, and families share them. |
| T4 | 0:50 | 1:05 | How do new volunteers get started? |
| T5 | 1:05 | 1:20 | Volunteer training is on the second Monday of each month. |
| T6 | 1:20 | 1:30 | Thank you for showing me around, Dara. |

## Build and check

1. Load both files. Play each segment and check that you hear its words inside its range. Fix your recording if needed.
2. Ask "When does the garden open for spring?" Expect T2 and 0:20–0:35. Ask "When is volunteer training?" Expect T5 and 1:05–1:20.
3. Ask "How many raised beds are there?" Expect T3 and 0:35–0:50. Ask "Where can visitors park?" Expect `found` false and no clip.
4. Feed your validator a made-up reply citing `T9`, then one citing T2 with a quote from T5. Check that both are rejected and nothing plays. Load a copy where T3 starts at 0:30 and check that it is refused.

## Hints

- Store times as seconds and format them only for display.
- With only six segments, you can send them all. Longer recordings need a search step first.

## Extra challenge

Make a transcript with speech-to-text. Run the same four questions and compare its answers and time ranges with your typed version.
