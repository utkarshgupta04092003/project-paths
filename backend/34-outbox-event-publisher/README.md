# 34. Outbox Event Publisher

Build an order API that saves each order with a message about it, then sends the message later. It helps a garden shop's packing desk hear about every order, even after a crash.

**Time:** about 8–12 hours

Before you start, you should know how to use a database transaction (several writes that all happen or none do), call one service from another, and stop and restart a process.

## What to build

Make three programs: the order API, a publisher, and a reader that receives events. An "outbox" is the saved list of events waiting to be sent.

- `POST /orders` takes `orderId`, `item`, and `quantity`, and returns `201`. Return `400` for empty text or a quantity that is not a whole number above zero. Return `409` for a used order ID. `GET /orders/{orderId}` returns `200`, or `404`.
- In one transaction, save the order and an `order_placed` event with a unique `eventId`, the order fields, status `pending`, and 0 attempts.
- `GET /outbox` returns `200` with `events` in creation order.
- Each publisher run sends pending events once, oldest first, to the reader's `POST /events`, then exits. It adds 1 to `attempts` before each send. It marks an event `sent` only after a `200` reply. On the first failed send, it stops the run.
- The reader returns `200` for new and repeated events. It handles each `eventId` once, even after a restart. Its `GET /summary` returns `200` with `handled`, `duplicates`, and `orderIds` in handling order, all kept after a restart.
- Add two test switches. One makes `POST /orders` fail between its two writes and return `500`. The other makes the publisher exit after a successful reply, before marking `sent`.

## Sample orders

| Order ID | Item | Quantity |
| :--- | ---: | ---: |
| o1 | Seeds | 2 |
| o2 | Trowel | 1 |

## Build and check

1. Save together. With the publisher not running, create o1. The outbox shows one pending event with 0 attempts. Create o1 again and get `409`. Create o2 with the failure switch and get `500`. `GET /orders/o2` returns `404`, and there is still one event.
2. Fail to send. Create o2 normally and get `201`. Stop the reader and run the publisher. o1 is pending with 1 attempt. o2 is pending with 0.
3. Crash after sending. Start the reader and run the publisher with the crash switch. The summary shows `handled` 1 and `duplicates` 0. o1 is still pending with 2 attempts, and o2 has 0.
4. Recover. Run the publisher normally. o1 is `sent` with 3 attempts, and o2 is `sent` with 1. The summary shows `handled` 2, `duplicates` 1, and `orderIds` o1, o2. Run it again, then restart the reader. The summary does not change.

## Hints

- The publisher cannot always tell whether an event arrived. Decide what it should do when unsure.
- In the reader, save "seen this ID" together with the work it did.

## Extra challenge

Add order cancellation. Make sure the reader never handles a cancellation before its order, even when two publishers run at once.
