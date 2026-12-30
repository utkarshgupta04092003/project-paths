# 53. Restaurant Menu Translation Studio

Build a studio that translates a made-up menu into Spanish and French with consistent dish and ingredient terms. It helps a small restaurant review unclear phrases before printing.

**Time:** about 9–13 hours

Before you start, you should know how to ask a language model for named fields, search text for terms, and track a status for each record. Someone should be able to read the translations. Any local or hosted model is fine.

## What to build

- Translate each item's name and description into both languages. Ask for `item_id`, `language`, `name`, and `description`. An empty description stays empty.
- When an English glossary term appears in a source field, the matching translated field must contain the approved term. Reject a glossary ingredient that the source does not mention. Ignore letter case and accept plurals.
- Keep a list of unclear words. `chips` means `fries` or `crisps`. Code gives such an item the status `needs_choice` and waits for a reviewer. Save the choice and use it for both languages.
- A passing translation is `draft`. A person can mark it `approved`. Only approved text appears in the printable menu.
- When a glossary term changes, mark affected translations `needs_update` and remove them from the printable menu.
- If a reply fails a check, retry once, then flag it for manual translation. Reject an item with a blank name.

## Sample glossary and menu

| English | Spanish | French |
| :--- | ---: | ---: |
| Harbor Stew | Harbor Stew | Harbor Stew |
| lentil | lenteja | lentille |
| coriander | cilantro | coriandre |
| chickpea | garbanzo | pois chiche |

| ID | Name | Description |
| :--- | :--- | :--- |
| M1 | Harbor Stew | Harbor Stew with chickpea and coriander. |
| M2 | Lentil Soup | Warm lentil soup with coriander. |
| M3 | Side of Chips | A small bowl of chips. |
| M4 | Chef's Surprise | |

## Build and check

1. Translate all four items. Expect six drafts (M1, M2, M4 in two languages) and two `needs_choice` (M3). M4's descriptions are empty. Approve the six.
2. Choose `fries` for M3, translate, and approve. Expect eight approved translations.
3. Change the Spanish term for coriander to `coriandro`. Expect only Spanish M1 and M2 to become `needs_update`, leaving six approved. Translate again, check for `coriandro`, and approve back to eight.
4. Feed your validator a made-up Spanish M2 reply with description `Sopa de lentejas con garbanzos.` It must be rejected for missing `coriandro` and adding `garbanzo`. Then give M4 an invented description and check that it is rejected.

## Hints

- Store which glossary entries each translation used.
- The source says nothing about M4's ingredients. An empty field is better than a tasty guess.

## Extra challenge

Back-translate approved text into English and let the reviewer compare it with the source.
