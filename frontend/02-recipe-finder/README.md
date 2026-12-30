# 02. Recipe Finder

Build a page that helps someone find a recipe using ingredients they already have.

**Time:** about 4–6 hours

Before you start, you should know how to show a list on a web page and respond when someone types or picks a filter.

## What to build

- Show each recipe's name, ingredients, and cooking time.
- Let users type part of a recipe name, pick one or more ingredients, and set a maximum cooking time. Each filter is optional.
- Show recipes that match every active filter. Match names in upper or lower case, and ignore extra spaces around the search text.
- Show how many recipes match. Add a clear button that resets every filter.
- Give each control a visible label and make it easy to use with a keyboard.

## Sample recipes

| Recipe | Ingredients | Minutes |
| --- | --- | ---: |
| Chickpea Salad | Chickpeas, cucumber, lemon | 15 |
| Tomato Pasta | Tomato, pasta, garlic | 25 |
| Lemon Pasta | Lemon, pasta, garlic | 20 |
| Cucumber Toast | Cucumber, bread, lemon | 10 |

## Build and check

1. Show all four recipes. Select lemon and pasta together. Only Lemon Pasta should appear.
2. Clear the ingredients. Search for “ PASTA ” and set the maximum time to 20 minutes. Only Lemon Pasta should appear. The 20-minute limit includes recipes that take exactly 20 minutes.
3. Add cucumber to that search. Check for zero matches and a message. Clear the filters and check that all four recipes return.
4. Use the keyboard to reach each filter, change a value, and clear the search.

## Hints

- Try each filter on its own before you use them together.
- Use the final list to count the matches.

## Extra challenge

Let users share a link that opens the page with the same filters already selected.
