# 30. Cross-Language Help Search

Build a help search that finds a page written in one language and answers in another, with a quote from the source. It helps users when no help page exists in their language.

**Time:** about 9–12 hours

Before you start, you should know how to rank text for a search (by translation or by embeddings, which are numbers that capture meaning) and check a language model's named fields. Use any local or hosted models that handle English, Spanish, and French.

## What to build

- Store help pages with an ID, language, title, and text. Let the user choose the question language: English or Spanish.
- Search first and show up to two page IDs, or none, before answering. With none, show "No supporting article" and skip the answer call.
- Ask for `status` (`answered` or `no_article`), `answer_language` (`en` or `es`), `answer` (at most 50 words, numbers as digits), and `citations` (each a page `id` and `quote`).
- Check that the language matches the choice. Cited pages must be search results, and quotes must appear exactly, in the original language. Answer numbers must occur in cited quotes.
- `answered` needs a citation. `no_article` has none. A blank question starts no search.
- If a reply fails a check, retry once, then show the found pages without an answer. A changed page must affect the next search.

## Sample pages

| ID | Language | Title and text |
| :--- | ---: | :--- |
| H1 | es | **Restablecer la contraseña.** Pulsa "Olvidé mi contraseña". Recibirás un enlace que caduca en 30 minutos. |
| H2 | en | **Billing dates.** Your demo plan is billed on day 5 of each month. |
| H3 | fr | **Changer la photo de profil.** Choisissez "Changer la photo". La taille maximale est de 2 Mo. |

## Test questions

| ID | Language | Question | Expected page |
| :--- | ---: | :--- | ---: |
| Q1 | en | How long does my password reset link last? | H1 |
| Q2 | es | ¿Qué día del mes me cobran? | H2 |
| Q3 | en | What is the largest profile photo I can upload? | H3 |
| Q4 | en | Can I pay with a gift card? | none |

## Build and check

1. Build search only. For Q1 to Q3, the expected page must be in the results.
2. Add answers for Q1 to Q3. Each is in the chosen language, cites the expected page, and contains 30, 5, or 2 respectively.
3. Ask Q4. Expect `no_article` or no search result, and no yes or no about gift cards. Change 30 to 15 in H1 and ask Q1 again. The answer and quote use 15.
4. Feed your validator a made-up reply to Q1 citing H1 with the quote "The link expires in 30 minutes", then one citing `H9`. Check that both are rejected.

## Hints

- Test search alone before judging answers. A wrong page leads to a wrong answer.
- A page on the same topic may still not answer the question.

## Extra challenge

Add French as a question language. Ask Q1 in all three languages and compare the search results.
