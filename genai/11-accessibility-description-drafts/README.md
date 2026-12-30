# 11. Accessibility Description Drafts

Build a tool that drafts short descriptions of classroom images for people who cannot see them. A reviewer checks every doubtful detail before the text is used.

**Time:** about 5–8 hours

Before you start, you should know how to send an image to a language model, ask for named fields, and save a small record. Use any local or hosted model that reads images.

## What to build

- Accept one JPEG or PNG image up to 5 MB. Reject other or unreadable files with an error, without calling the model. Saved text stays unchanged.
- Ask for `description` (at most 40 words) and `objects` (up to 8), each with `name`, `colour` (or null), and `certain` (true or false). A reply with missing or wrong fields gets one retry, then an error.
- List objects marked `certain: false` under "Needs a check". The reviewer chooses keep or remove for each.
- Allow approval only when every doubtful object has a choice and no removed name appears as a whole word in the description. The reviewer can edit the text, which returns it to draft.
- Let the reviewer ask a question about the image. The reply is `answer` (text or null) and `visible` (true or false). If `visible` is false, `answer` must be null, and the tool shows "Not visible in this image".
- Keep approved text after a restart. If the same file is uploaded again, show the saved text and ask before replacing it.

## Sample images

Make these yourself with a camera or drawing program. Keep people and real names out.

| File | What to put in it |
| :--- | :--- |
| `desk.jpg` (1200 × 900) | A plain yellow mug with no writing, left of an open notebook with blank pages |
| `far.jpg` (1200 × 900) | The same scene, plus a small dark blob about 16 × 10 pixels in the top right |
| `broken.jpg` | A text file containing `hello`, renamed to this |

Made-up reply for `far.jpg`:

- `description`: "A yellow mug and a notebook, with a cat in the corner."
- `objects`: mug (yellow, certain), notebook (null, certain), cat (null, not certain)

## Build and check

1. Upload `desk.jpg`. Check that the draft mentions a mug and a notebook, the mug's colour is yellow, and no brand or person is named. Approve it.
2. Load the made-up reply for `far.jpg`. Check that `cat` needs a check and approval is blocked. Choose remove: approval stays blocked. Delete the cat from the text, then approve.
3. Upload `broken.jpg`. Check for an error, no model call, and both approved texts unchanged.
4. Ask of `desk.jpg`, "What is written on the mug?" Expect "Not visible in this image". Then feed your validator a made-up reply with a 41-word description, and one with `visible: false` and `answer: "Hello"`. Check that both are rejected.

## Hints

- A model may sound sure about a guess. Compare each object with the image yourself.
- Store the draft and the approved text separately, so a new draft cannot overwrite reviewed work.

## Extra challenge

Let reviewers switch between a brief label of at most 10 words and the longer description, each approved on its own.
