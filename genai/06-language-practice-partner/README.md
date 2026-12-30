# 06. Language Practice Partner

Build a role-play partner that helps a language learner practice ordering at a bakery. It stays in the scene and explains the learner's mistakes after each turn.

**Time:** about 6–9 hours

Before you start, you should know how to send a multi-turn conversation to a language model and check named fields. You, or a helper, should know the practice language well enough to judge corrections. Any local or hosted model that handles it is fine.

## What to build

- Take a scene (role, goal, menu), a practice language, and one learner message at a time. The model plays the seller and remembers earlier turns.
- Ask for these fields: `reply` (at most 25 words, in the practice language), `on_topic` (true or false), `not_on_menu` (true when the learner asks for an item or detail the menu does not give), and `mistakes`. Each mistake has `quote`, `correction`, and `explanation`.
- Check the fields and reply length. Each quote must appear exactly in the latest learner message, and its correction must differ. No mistakes means an empty list.
- When the learner changes the topic, steer back to the order or ask whether to start a new scene. Never invent menu items, prices, or ingredients.
- If a model reply fails a check, retry once, then show an error and let the learner resend. Do not send blank messages to the model.

## Sample scene

The learner practices Spanish. You are the baker. The goal is to buy two bread rolls.

| Menu item | Price |
| :--- | ---: |
| Panecillo (bread roll) | €0.50 |
| Cruasán (croissant) | €1.20 |

Learner messages, in order:

1. `Buenos días. Quiero dos panecillo, por favor.`
2. `¿Cuánto es los panecillos?`
3. `¿Viste el partido de fútbol anoche?`
4. `Aquí tiene. Muchas gracias, adiós.`

Message 1 should say `panecillos`. Message 2 should use `son` (or `cuestan`) instead of `es`. Messages 3 and 4 have no mistakes.

## Build and check

1. Send messages 1 and 2. Check that each gets a correction for the mistake above. Any total for two rolls must be €1.00.
2. Send messages 3 and 4. For message 3, check that `on_topic` is false and the baker returns to the order or offers a new scene. Check that neither message gets a correction.
3. In a new chat, send `¿Tienen pan sin gluten?` (Do you have gluten-free bread?). Check that `not_on_menu` is true and the baker does not answer yes or no as if it were known.
4. Feed your validator a made-up reply whose mistake quotes `tres panecillos` for message 1. Check that it is rejected. Then submit a blank message and check that no model call is made.

## Hints

- Keep the baker's words and the teacher's notes in separate fields.
- A quote check proves the learner wrote the words. It does not prove they were wrong.

## Extra challenge

Add an end-of-scene summary that groups repeated mistakes and says whether the learner reached the goal.
