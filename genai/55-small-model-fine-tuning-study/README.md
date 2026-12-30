# 55. Small Model Fine-Tuning Study

Fine-tune a small model (train it further on your examples) to turn equipment requests into named fields. The study helps a club decide, with evidence, whether training was worth it.

**Time:** about 12–18 hours

Before you start, you should know how to run a training script, read a loss value (the training error), and save settings. You need a small trainable model and a computer or free hosted notebook that can train it.

## What to build

- Extract `action` (reserve or cancel), `item` (projector, tripod, speaker, or tablet), `quantity` (1 to 9), and `day` (Monday to Friday, or null).
- Score the starting model, train, then score again with the same instruction, settings, and evaluation set.
- Block training if any request is in both sets, ignoring case and punctuation.
- Count a reply with unreadable format, missing fields, or disallowed values as four wrong fields. Never repair it by hand.
- Report correct fields per field and overall, exact records (all four right), and cases that training broke.
- Save the data split, model name, settings, random seed, and every reply.

## Sample data

Generate training requests from every combination of the two actions, four items, quantities 2 to 5, and five days:

- `Please {action} {quantity} {item}s for {day}.`
- `I need to {action} {quantity} {item}s on {day}.`
- `{day}: {action} {quantity} {item}s, please.`

Add `Please {action} {quantity} {item}s.` with null day, without days. This gives 512 examples.

Evaluation set:

| ID and request | Action | Item | Quantity | Day |
| :--- | ---: | ---: | ---: | ---: |
| E1 Could you hold 2 tripods on Monday? | reserve | tripod | 2 | Monday |
| E2 Scrap my booking of 4 tablets, Thursday. | cancel | tablet | 4 | Thursday |
| E3 Book 3 speakers for Tuesday. | reserve | speaker | 3 | Tuesday |
| E4 We no longer want the 5 projectors on Friday. | cancel | projector | 5 | Friday |
| E5 Set aside 2 tablets. | reserve | tablet | 2 | null |
| E6 Wednesday needs 4 speakers, hold them. | reserve | speaker | 4 | Wednesday |
| E7 Drop the order for 3 tripods on Monday. | cancel | tripod | 3 | Monday |
| E8 Can we get 5 tablets on Thursday? | reserve | tablet | 5 | Thursday |
| E9 Cancel 2 projectors, please. | cancel | projector | 2 | null |
| E10 Put 4 projectors under my name for Tuesday. | reserve | projector | 4 | Tuesday |

## Build and check

1. Score made-up "before" replies that match the labels except: E1 action cancel; E2 unreadable; E4 action reserve; E5 day Monday; E7 action reserve; E9 quantity 3. Expect action 6/10, item 9/10, quantity 8/10, day 8/10, overall 31/40, exact 4/10.
2. Score made-up "after" replies that match except: E5 day Friday; E7 action reserve. Expect overall 38/40, exact 8/10, and no newly broken cases.
3. Copy `Please reserve 3 projectors for Friday.` into the evaluation set. Expect one overlap and blocked training. Remove it.
4. Feed the scorer `quantity: 12` for E3 and check that all four fields count as wrong. Then run your real before-and-after study. Report the result even if scores fall.

## Hints

- Try a ten-example training run first to catch format errors.
- Do not tune training examples to copy evaluation sentences.

## Extra challenge

Train with 64 and 512 examples and compare the gains.
