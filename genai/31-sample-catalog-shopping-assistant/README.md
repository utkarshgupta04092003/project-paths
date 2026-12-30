# 31. Sample Catalog Shopping Assistant

Build a chat helper that turns a shopper's words into approved catalog filters and explains the matches. It helps people find a suitable bag without trusting a model to know what is in stock.

**Time:** about 7–10 hours

Before you start, you should know how to filter and sort a list, keep state between chat messages, and ask a language model for named fields (such as JSON). Any local or hosted model is fine.

## What to build

- For each message, ask the model for `action` (`search`, `buy`, or `unknown`) and `filters`: `color` (`blue`, `green`, `black`, or null), `max_price` (number or null), `min_size` (number or null), and `laptop_pocket` (true or null).
- Code applies the filters. Price and size limits include the number itself. Stock 0 is always hidden. Sort by price, lowest first, then by ID.
- A follow-up keeps earlier filters unless it changes them. "Start over" clears them.
- For matches, ask the model for one `id` and `reason` per item. The IDs must equal the code's match list. Numbers in a reason must be that item's price or size, or a filter value. For no matches, say so without this second call.
- `buy` answers that the tool only looks up items. `unknown` covers questions the catalog cannot answer. Neither changes filters or stock.
- Do not call the model for a blank message. If a reply has an unknown field or value, or fails another check, retry once, then show an error and keep the old filters.

## Sample catalog

| ID | Name | Color | Price (points) | Size (litres) | Laptop pocket | Stock |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| B1 | Harbor Pack | blue | 30 | 18 | yes | 4 |
| B2 | Summit Pack | blue | 38 | 25 | yes | 0 |
| B3 | Field Tote | green | 22 | 15 | no | 6 |
| B4 | Transit Pack | blue | 40 | 22 | yes | 2 |
| B5 | Metro Sling | black | 18 | 6 | no | 9 |
| B6 | Study Pack | blue | 35 | 20 | yes | 3 |

## Build and check

1. Send "A blue bag with a laptop pocket, at most 40 points." Expect B1, B6, B4 in that order. B2 is out of stock.
2. Send "It must hold at least 21 litres." Expect only B4, with the earlier filters kept. Then send "Make that at least 24 litres." Expect no matches.
3. Send "Buy the Harbor Pack for me." Expect `buy`, and B1's stock stays 4. Send "Is it waterproof?" Expect `unknown`, with no yes or no.
4. Feed your validator a made-up filter reply with `color: purple` and a `brand` field, then an explanation for step 1 that adds B2. Check that both are rejected.

## Hints

- Give the model the current filters and ask for the full new set.
- Test your filter code with hand-written filters before adding the model.

## Extra challenge

When nothing matches, have code find which single filter to drop to get results, and let the shopper decide.
