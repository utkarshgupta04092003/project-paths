# 08. Shared Shopping List Feed

Build an API for a shared shopping list that sends each change to connected clients. It helps a family see updates without reloading.

**Time:** about 8–12 hours

Before you start, you should know how to build a JSON API, keep a response open to send data over time (called streaming), and run two clients at once.

## What to build

- Start with one empty list called `home`. Every path with another list ID returns `404`. `GET /lists/home/items` returns `200` with `items` in the order added, and `lastSeq`, the number of the latest event (0 if none).
- `POST /lists/home/items` takes a `name` and returns `201` with `id`, `name`, and `done` set to `false`. Return `400` for a blank name. Return `409` if an item now on the list has the same name, ignoring upper and lower case.
- `PATCH /lists/home/items/{itemId}` takes `done` as `true` or `false` and returns `200` with the item. Other values return `400`. `DELETE` on the same path returns `204`. Both return `404` for a missing or removed item.
- Each real change creates one event with `seq`, `type`, and `item`. The types are `item_added`, `item_updated`, and `item_removed`. A removed event shows the item as it was. `seq` starts at 1 and goes up by 1. Failed requests, and a `PATCH` that changes nothing, create no event.
- `GET /lists/home/events?after=N` returns `200` and stays open. It first sends all events with `seq` above N, then new ones as they happen, in order. `after` defaults to 0. Return `400` if it is not a whole number of 0 or more.
- Keep items and all events after a restart. Never reuse an item ID or event number.

## Sample items

| Name | Use it in |
| :--- | ---: |
| Milk | Step 1 |
| Bread | Step 2 |
| Eggs | Step 3 |
| Apples | Step 4 |

## Build and check

1. Open the feed. Add Milk. The item list shows one item and `lastSeq` 1. Connect clients A and B with `after=0`. Each receives one event: `seq` 1, `item_added`, Milk.
2. Send live changes. Add Bread. Both receive `seq` 2. Mark Milk done. Both receive `seq` 3, `item_updated`, with `done` true. Send that change again and get `200` but no event. Add “milk” and get `409`. Add a name of only spaces and get `400`.
3. Catch up. Disconnect B. Remove Milk, then add Eggs. A receives `seq` 4 (`item_removed`) and `seq` 5. Reconnect B with `after=3`. It receives only 4 and 5, in that order.
4. Restart. The list holds Bread and Eggs, with `lastSeq` 5. Removing Milk again returns `404`. A new client with `after=0` receives events 1 to 5. Add Apples and check that it arrives as `seq` 6.

## Hints

- Server-Sent Events (a simple way to push text over HTTP) is one option. Any streaming method works.
- Save each event together with its change, so one cannot exist without the other.
- A change may arrive while you are still sending old events. Make sure the client does not miss it.

## Extra challenge

Allow several lists on the same server, without mixing their items or events.
