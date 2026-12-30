# 03. Message Spam Filter

Build a filter that learns from labelled messages whether a new one is spam (unwanted advertising) or ham (a normal message). It helps a made-up study group keep its chat readable.

**Time:** about 8–11 hours

Before you start, you should know how to split text into words, count them in a map, and multiply probabilities.

## What to build

- Turn text into words: lowercase it, then split at every character that is not a–z or 0–9. Drop empty pieces. Count repeated words every time.
- Train a naive Bayes filter, which treats words as independent clues. For each class, `P(word) = (count of word + 1) / (all words in class + vocabulary size)`. The vocabulary is every different training word. The `+1` stops any chance becoming zero.
- Each class starts with a prior: its share of the training messages. Multiply the prior by `P(word)` for each known word in the message.
- Spam probability is `spam score / (spam score + ham score)`. Label it spam when this is at least the threshold, 0.5 by default.
- Ignore unknown words. If none are known, or the message is empty, answer `unsure`.
- Report accuracy, precision (share of spam labels that were right) and recall (share of real spam found).
- Save the counts and predict after a restart.

## Sample data

Training:

| Message | Label |
| :--- | ---: |
| win free prize | spam |
| free cash now | spam |
| win cash now | spam |
| claim free prize | spam |
| lunch at noon | ham |
| see you at lunch | ham |
| are you free now | ham |
| meet at noon | ham |

Test. Never add these to the counts:

| ID and message | Label |
| :--- | ---: |
| T1 free prize | spam |
| T2 lunch at noon | ham |
| T3 Win CASH!! | spam |
| T4 are you free | ham |
| T5 claim your cash | spam |
| T6 see you soon | ham |
| T7 claim at noon | spam |
| T8 free now? | ham |

## Build and check

1. Train. Expect 13 vocabulary words, 12 spam words and 14 ham words.
2. Show spam probabilities for T1–T8, to three decimals: 0.875, 0.034, 0.913, 0.296, 0.875, 0.163, 0.174, 0.778.
3. With threshold 0.5, T7 is missed and T8 is a false alarm. Expect accuracy 6/8, precision 3/4 and recall 3/4. A baseline that always says ham scores 4/8.
4. Set the threshold to 0.8: expect accuracy 7/8, precision 3/3 and recall 3/4. Restart, then check `free free` gives 0.823 and `hello!!!` gives `unsure`. Do not pick a final threshold from these test results.

## Hints

- Print each word's two probabilities while debugging.
- Long messages make tiny products. Adding logarithms avoids this.

## Extra challenge

Show the three words that pushed each message most strongly toward spam.
