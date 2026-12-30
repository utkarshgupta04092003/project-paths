# 12. Translation Glossary Checker

Build a tool that translates school notices and flags terms that break an approved glossary (a list of required translations). It helps staff keep the same wording in every notice.

**Time:** about 5–8 hours

Before you start, you should know how to ask a language model for named fields, split text into sentences with IDs, and search for whole words. You need no Spanish: the sample gives the wording to check.

## What to build

- Take numbered sentences and a glossary. Each entry has English forms and approved Spanish forms. Reject a glossary that lists one English form twice.
- Ask for `sentences`, each with `id` and `translation`. Every ID must appear exactly once, with a translation that is not blank. Retry a bad reply once, then show an error.
- If an English sentence uses a term, its translation must contain an approved form. Match whole words and ignore capitals. Unused terms require nothing.
- Every number written with digits in the English must also appear in the translation.
- Show flags beside each sentence. A person can edit a translation, and checks run again. Approval needs zero flags. Editing approved text returns it to draft.
- Do not call the model for empty text. With an empty glossary, run only the number check.

## Sample notice and glossary

| ID | Sentence |
| :--- | :--- |
| S1 | Please finish your homework before Friday. |
| S2 | Report cards go home on June 12. |
| S3 | Bring your signed report card back by June 19. |

| English forms | Approved Spanish forms |
| :--- | :--- |
| homework | tarea, tareas |
| report card, report cards | boletín de notas, boletines de notas |
| field trip, field trips | excursión, excursiones |

Hand-made draft for testing:

- S1: `Por favor, termina los deberes antes del viernes.`
- S2: `Las calificaciones se envían a casa el 12 de junio.`
- S3: `Devuelve el boletín de notas firmado a más tardar el 19 de junio.`

## Build and check

1. Translate the notice with the glossary. Check for S1–S3, and that "field trip" is shown as not used. Any flag must name its sentence and term.
2. Load the hand-made draft instead. Expect two flags: homework in S1 and report card in S2. S3 passes, and approval is blocked.
3. Change S1 to `Por favor, termina la tarea antes del viernes.` One flag remains. Change S2 to `Los boletines de notas se envían a casa el 21 de junio.` Now the only flag is the missing number 12. Change 21 to 12 and approve.
4. Feed your validator a made-up reply that lists S1 twice and leaves out S3. Check that it is rejected. Submit empty text and check that no model call is made.

## Hints

- Find which terms the English uses before you look at the Spanish.
- Test your word matching on accented letters. Some tools treat `í` as the end of a word.

## Extra challenge

Let the glossary list banned words for a term, such as `deberes`. Flag them even when an approved form is also present.
