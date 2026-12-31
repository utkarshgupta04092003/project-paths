# 14. Garden Card Relay

Build a card game for two players on one screen, where each grows a garden and spoils the other's. It suits friends who want a quick match with some bluff and planning.

**Time:** about 8–12 hours

Before you start, you should know lists and how to track a game state, such as whose turn it is.

## What to build

- On a turn, click one hand card to play or discard it. Then draw the top deck card, if any, to the right end of your hand. Slots are numbered from 1, left to right, with no gaps.
- **P1–P5** adds a plant worth that number to your garden.
- **Rain** adds 2 to your newest plant.
- **Fence** protects your newest plant. It cannot be played on a fenced one.
- **Frost** removes the opponent's newest unfenced plant.
- **Swap** trades one of your remaining cards with one of the opponent's, by slot number. Each card takes the other's place.
- A card with no valid target cannot be played, but can be discarded. A rejected play changes nothing.
- Score is the total of your plants. Reaching 12 wins at once. Otherwise, when both hands and the deck are empty, the higher score wins, then more plants, then it is a draw. A player with no cards is skipped.
- Hide hands behind a "pass the device" screen. **New game** restarts. Test mode loads hands and a deck, and reads moves.

## Sample games

Hands and deck are listed left to right; the deck's first card is drawn first.

```text
Game 1  A: P3, Rain, Swap     B: P4, Frost, P2
        Deck: P5, Fence, P1, Frost, P2, Rain, P4, Swap
Game 2  A: P5, Rain, P5       B: P1, P1, P1       Deck: P1, P1
Game 3  A: P2, P3             B: P3, Rain         Deck: empty
```

A starts every game. In the moves below, `A1` means A plays slot 1.

## Build and check

1. In Game 1, A tries `A2`: rejected, no plant yet. Play `A1 B1 A1 B2`. Scores are A 5, B 6. A holds Swap, P5, P1; B holds Frost, Fence, Frost.
2. Play `A2`, then `B1`: A goes from 10 to 5. Then A plays slot 1 (Swap), trading remaining slot 1 with B's slot 3. A now holds Rain, P2, P4; B holds Fence, Frost, P1. Play `B1` (Fence): B draws the last card.
3. Play `A1` (A has 7), `B1` (A has 0), `A2`, `B1`, `A1`. A has 6, B has 7. B's Swap is rejected because A has no cards, so B discards it. B wins.
4. Game 2: play `A1 B1 A1 B1 A1`. A wins at exactly 12. Game 3: play `A1 B1 A1 B1`. Both have 5, and A wins with two plants against one. **New game** restores the starting cards and empty gardens.

## Hints

- Write each card as data plus one function that checks and applies it.
- Check that a move is valid before removing the card from the hand.

## Extra challenge

Add a computer opponent that may look only at its own hand and both gardens.
