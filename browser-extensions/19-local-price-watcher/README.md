# 19. Local Price Watcher

Build an extension that watches a practice shop on your computer and tells you about useful price drops. It helps you learn how monitoring tools avoid noisy alerts.

**Time:** about 12–16 hours

Before you start, you should know `fetch`, JSON, extension storage and alarms (timers that can wake the extension).

## What to build

- Watch items by id, with an optional target price. Check `http://localhost:8000/shop.html` every minute and on "Check now", bypassing the cache. Automatic checks can be paused.
- A good price is a whole number, and the item is in stock. Otherwise show `unreadable`, `sold out` or, if absent, `gone`, and keep the last good price.
- Notify `Target reached` when a good price is at or below target and the last good price was above it, or did not exist.
- Otherwise notify `Big drop` when the price is at least 10% below the last good price. Never send two notices for one item in one check.
- If the page cannot be fetched or its data parsed, change no prices. The third failure in a row sends one `Shop unreachable`. Success resets the count.
- Show notices in a log too, because the system may mute them.
- Permissions: `alarms`, `notifications`, `storage`, and host permission `http://localhost/*` to fetch the shop.

## Sample shop

Targets: kettle 900, lamp none, pan 500, fan 1500, mug none, bag 200, chair 3000. `shop.html` holds one data block; `"stock":false` means sold out. Edit it for each round.

```html
<!doctype html><title>Shop</title>
<script type="application/json" id="catalog">
[{"id":"kettle","price":1200,"stock":true},
 {"id":"lamp","price":800,"stock":true}]
</script>
```

Add the other items. `-` means absent, `sold` means price 900 and sold out, `text` means `"free"`, and `blank` means no price field.

| Item | R1 | R2 | R3 | R4 | R5 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| kettle | 1200 | 1080 | 900 | 950 | 900 |
| lamp | 800 | 721 | 649 | 649 | 500 |
| pan | 500 | 450 | 450 | blank | 450 |
| fan | 1600 | sold | 1500 | 1500 | 1350 |
| mug | 100 | text | 90 | 90 | 90 |
| bag | 250 | 250 | 150 | - | 180 |
| chair | - | - | - | 3000 | 3000 |

## Build and check

Pause automatic checks. Use "Check now".

1. R1: one notice, pan target.
2. R2: kettle and pan big drops only. R3: kettle, fan and bag targets, and mug big drop. Lamp stays silent.
3. R4: only chair target. R5: kettle target, lamp and fan big drops. The log has 11 notices. Checking R5 again adds none.
4. Stop the server and check 4 times: one `Shop unreachable`, after the third. Restart it and check once. Restart the browser (in Firefox, reload the extension instead): prices and log remain. Set kettle to 800, resume automatic checks and wait about a minute: one kettle big drop appears. The manifest lists exactly the permissions above.

## Hints

- Write one function from old item state and new reading to new state and notice.
- A background service worker has no HTML parser. You only need to extract one data block.
- Make sure the alarm exists whenever the background script starts.

## Extra challenge

Draw each item's last five changed prices as a small chart.
