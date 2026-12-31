# 08. Barcode Pantry

Build a phone app that scans food packets and tracks what is at home. It helps a household use food before it expires.

**Time:** about 18–24 hours

Before you start, you should know how to use a camera and a barcode reading tool, save related records, compare dates, and handle denied permission.

## What to build

- Scan or type an EAN-13 code (13 digits). To check it, add the first 12 digits, multiplying every second one by 3, starting with the second. The last digit must equal `(10 - sum mod 10) mod 10`, where mod means remainder.
- For an unknown code, ask for a product name. Remember it for later. No online product database is needed.
- Add 1–99 items with an optional expiry date. Stock of one product with the same date (or no date) is combined into one batch.
- **Use one** takes from the earliest dated batch, including an expired one. Undated stock is used last. Never go below zero.
- **Pantry** lists products with stock, A–Z, with total and earliest expiry. **Expired** has batches dated before today. **Soon** has dates from today through 7 days ahead.
- One scan opens one form, even if the code stays in view. Adding needs a confirming tap.
- Camera denial leaves typing available. A screen reader announces the found product. Stock survives restarts and rotation.
- Add a test setting that fixes today's date until you turn it off.

## Sample stock

Set today to 10 August 2027. Make barcode images with any free EAN-13 generator, or type the codes.

| Add in this order | Code | Quantity | Expiry |
| :--- | ---: | ---: | ---: |
| Oat milk | 2000000000015 | 2 | 20 August |
| Oat milk | 2000000000015 | 1 | 17 August |
| Tomato soup | 2000000000022 | 3 | 9 August |
| Rice | 2000000000039 | 1 | none |
| Oat milk | 2000000000015 | 1 | 20 August |

## Build and check

1. Type the codes and add the stock. Pantry shows Oat milk 4 (17 August), Rice 1, and Tomato soup 3 (9 August). Expired holds the soup. Soon holds one oat milk, dated 17 August.
2. Use one oat milk. It has 3, dated 20 August, and Soon is empty. Set today to 13 August. Soon now holds those three.
3. Use three more. Oat milk leaves Pantry and cannot be used again. Restart, then type its code: the name is already filled.
4. Type `2000000000016`: it is rejected. Deny the camera and type `2000000000046`: it asks for a name. Cancel. Allow the camera, hold the rice barcode in view for five seconds, and confirm one item once. Rice has 2. Rotate and check again.

## Hints

- A product and a batch of that product are different records.
- Pause scanning while a form is open.
- Some simulators have no camera. A real phone or a webcam-linked emulator can help.

## Extra challenge

Put used-up products on a shopping list and remove them when stock is added.
