# 01. Bill Splitter

Build a phone app that adds a tip to a bill and splits it between friends. It helps a group pay the exact total without arguing over coins.

**Time:** about 4–8 hours

Before you start, you should know how to show text fields, buttons and a list in a phone app, respond to a tap, and save a small amount of data on the device.

## What to build

- A person enters a bill total, a tip as a whole percent from 0 to 30 (empty means 0), and a list of names. Names can be added and removed. The amount field opens a number keyboard.
- The total must be above zero, with at most two digits after the dot. Trim spaces from names. A split needs 2 to 20 different, non-empty names. `Asha` and `asha` count as the same name.
- When anything is invalid, show a message beside the problem and show no amounts.
- Work in cents (hundredths). Tip = total × percent ÷ 100, rounded to a whole cent, with halves rounded up.
- Divide total plus tip equally. Give each leftover cent to one person, starting from the top of the list. Show the tip, the new total and each person's amount with two decimals.
- The bill stays after rotating the phone or closing and reopening the app.
- At the largest system text size, the screen scrolls and no text is cut off. A screen reader (software that reads the screen aloud) reads each person's name with their amount.

## Sample bills

| Bill | Total | Tip | People, in order |
| :--- | ---: | ---: | ---: |
| A | 100.00 | 10 | Asha, Ben, Chitra |
| B | 85.45 | 15 | Asha, Ben, Chitra, Dev |
| C | 10.50 | 5 | Asha, Ben |

## Build and check

1. Enter bill A. The tip is 10.00 and the new total is 110.00. Asha pays 36.67, Ben 36.67 and Chitra 36.66. Remove Ben. Asha and Chitra now pay 55.00 each.
2. Enter bill B. The tip is 12.82 and the new total is 98.27. The first three people pay 24.57 each and Dev pays 24.56. Then enter bill C. The tip is 0.53, the new total is 11.03, Asha pays 5.52 and Ben pays 5.51.
3. Starting from bill C, try these one at a time, undoing each before the next: a total of `0`, a total of `12.345`, a tip of `31`, a third person named ` asha `, and removing Ben so only one person remains. Each shows a message and no amounts.
4. Restore bill C. Rotate the phone, then force-close and reopen the app. The same amounts show. Turn on the largest text size and reach every amount by scrolling. Turn on the screen reader and listen to both rows. If your simulator has no working screen reader, check the labels with the platform's accessibility inspection tool instead.

## Hints

- Turn the typed text into whole cents before doing any sums. Decimal fractions can be slightly wrong.
- Integer division gives each share. The remainder tells you how many people pay one cent more.
- Keep the calculation separate from the screen so you can try it on its own.

## Extra challenge

Let one person take more than one share, for example when paying for a child too.
