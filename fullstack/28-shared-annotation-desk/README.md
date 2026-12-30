# 28. Shared Annotation Desk

Build a place where readers highlight a document and discuss their notes. It helps a group review text, even after the text is revised.

**Time:** about 22–30 hours

Before you start, you should know how to read a text selection in a browser, save versions of a record, and control who can see each item.

## What to build

- A reader selects text in one paragraph and adds a note of 1–500 characters, **Shared** or **Private**. Save the version, paragraph, position, and quote.
- Others can read and reply to Shared notes. A Private note is sent only to its author. Changes appear within 5 seconds.
- Only the author can mark a thread **Resolved** or reopen it. Its highlight stays visible.
- An editor publishes new versions. Search the whole new text for each exact quote. One match: move the highlight there. None or several: mark it **Needs review**, keeping its quote and replies.
- Old versions stay readable, with highlights in their original places.
- The server enforces these rules. It rejects highlights on old versions, or with quotes that do not match their position.
- Everything stays after a restart.

Use simple test accounts: Tara and Ugo (readers), and Wen (editor).

## Sample document

| Paragraph | Version 1 | Version 2 |
| :--- | :--- | :--- |
| 1 | The Millbrook pond sits behind the old school. | (unchanged) |
| 2 | Volunteers test the water every Monday. | Volunteers test the water every Friday. |
| 3 | Frogs return to the reeds in early spring. | A wooden bench faces the north bank. |
| 4 | A wooden bench faces the north bank. | Frogs return to the reeds in early spring. |
| 5 | Visitors should stay on the marked path. | Visitors should stay on the marked path. Dogs on the marked path need a leash. |

| Highlight | Author | Paragraph | Quote | Visibility | Note |
| :--- | ---: | ---: | ---: | ---: | :--- |
| H1 | Tara | 2 | every Monday | Shared | Still the test day? |
| H2 | Ugo | 3 | early spring | Shared | Which month? |
| H3 | Tara | 5 | marked path | Shared | Is it signposted? |
| H4 | Ugo | 4 | north bank | Private | Visit here. |

## Build and check

Give each person a separate browser session (a window with its own sign-in).

1. Add H1–H4 on version 1. Tara sees three; Ugo sees four. From Tara's session, request H4 straight from the server by its ID (skipping the page). Nothing private is returned.
2. Tara replies "Probably March" to H2. Ugo sees it without reloading and resolves the thread. Its highlight remains. Tara's direct request to reopen it is rejected.
3. Wen publishes version 2. H2 moves to paragraph 4, still Resolved with its reply. H1 and H3 need review. Ugo sees H4 in paragraph 3; Tara does not. Version 1 still shows the original places.
4. From Tara's session, directly send a new highlight on version 1 and a publish request. Both are rejected. Restart the server and repeat the step 3 checks.

## Hints

- A paragraph number alone cannot follow text that moves.
- Keep each highlight's original anchor (its saved place) as well as its new one.

## Extra challenge

Show notes from two versions side by side.
