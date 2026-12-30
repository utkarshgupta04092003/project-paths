# 04. Help Center Search

Build a help tool for a made-up library. It should find useful sections before asking a model to write an answer.

**Time:** about 6–9 hours

Before you start, you should know how to ask a model to answer from supplied text and check its sources.

## What to build

- Store help articles with an ID and title. Break longer articles into small sections that keep the article ID.
- For each question, rank the sections by how useful they seem. This is called retrieval. Start with keyword matching and send at most three sections to the model.
- Have the model answer from those sections and name the source article for each fact. If the sections do not answer the question, say so.
- Keep a small set of questions with expected article IDs and facts. Check whether search found the right article and whether the answer used it correctly.

## Sample articles

| ID | Title | Facts |
| --- | --- | --- |
| L1 | Renew a loan | Renew a book once in your library account. Books on hold for another reader cannot be renewed. |
| L2 | Replace a card | Bring photo ID to the front desk. A replacement card costs ₹50. |
| L3 | Reserve a study room | Book a room online up to seven days ahead. A booking may last up to two hours. |
| L4 | Return a book | The outdoor return slot stays open after closing. Return board games at the front desk. |
| L5 | Library printing | Use your library card at the print station. A black-and-white page costs ₹2. |

## Build and check

1. Search for “How much does a replacement card cost?” Check that L2 is among the chosen sections. The model should say ₹50 and cite L2.
2. Ask “Can I renew a book someone else has put on hold?” Check for L1 and a no answer. Then ask “Can I book a study room for three hours?” Check for L3 and the two-hour limit.
3. Ask “Do you sell bus passes?” Check that the answer says the articles do not cover that.
4. Try fresh wording for the three supported questions. Record search hits and correct answers separately so you know which part failed.

## Hints

- Keep a copy of the selected sections during testing. It helps you see whether the search missed the answer or the model misread it.
- See [Hugging Face's retrieval evaluation guide](https://huggingface.co/learn/cookbook/en/rag_evaluation) for ways to compare search setups.

## Extra challenge

Try ranking by meaning as well as by keywords. Compare both on the same questions and report where each works better.
