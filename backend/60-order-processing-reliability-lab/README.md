# 60. Order Processing Reliability Lab

Build a pretend shop that holds stock, charges a simulated payment, and books a shipment. It helps a team check that failures never sell, charge, or ship the same thing twice.

**Time:** about 18–28 hours

Before you start, you should know how one service calls another with a time limit, how to update stock safely, and how to resume a half-finished task.

## What to build

- The shop sells 5 mugs. Payment and shipping are separate fake services with saved records. `GET /payments` and `GET /shipments` return `200` with successful ones only.
- `POST /orders` takes `orderId` and `quantity` (a whole number above 0). It holds stock and returns `201` with state `reserved`. Repeating it unchanged returns `200`. A changed repeat or too little stock returns `409`. Bad input returns `400`.
- `POST /orders/{id}/process` advances as far as possible and returns `200` with `state`: `reserved`, `paid`, `shipped`, or `payment_failed`. Finished orders do not change. `GET /orders/{id}` returns `200`; unknown orders return `404` on both paths.
- A declined payment releases the held stock. A timeout (no reply within 2 seconds) keeps the order where it was.
- `GET /stock` returns `200` with `available`, `held`, and `shipped`. Their sum is always 5.
- `PUT /admin/faults` takes `payment` (`ok` or `decline`), `shipping` (`ok` or `timeout_after_accept`), and `crashAfterCharge` (true or false), returning `200`. The timeout saves the shipment but delays its reply. A crash exits the shop before it saves `paid`, and happens only once.
- Keep all records after a restart.

## Sample orders

| Order | Quantity | Failure to set |
| :--- | ---: | ---: |
| A | 2 | none |
| B | 1 | payment declines |
| C | 1 | shipping times out |
| D | 1 | crash after charge |

## Build and check

Stock is written as available / held / shipped. Reset each fault to normal before the next step.

1. Succeed. Reserve A: 3 / 2 / 0. Process: `shipped`, 3 / 0 / 2, one payment and one shipment. Repeating the order gets `200`; quantity 1 gets `409`.
2. Decline. Reserve B: 2 / 1 / 2. Process: `payment_failed`, 3 / 0 / 2. Process again: unchanged. B has no payment or shipment.
3. Time out. Reserve C. Process: `paid`, 2 / 1 / 2, though C already has a shipment. Restore shipping and process: `shipped`, 2 / 0 / 3, still one shipment for C.
4. Crash and compete. Reserve D: 1 / 1 / 3. Process; the shop exits. Restart: D is `reserved`, with one payment. Process: `shipped`, 1 / 0 / 4, still one payment for D. Now send ten orders `E1`–`E10`, quantity 1, at once: one gets `201`, nine `409`. Process the winner twice at once. End with 0 / 0 / 5, four payments, and four shipments.

## Hints

- A timeout does not tell you whether the work happened.
- Give each outside action an ID that stays the same on retries.
- Stock changes and order state should be saved together.

## Extra challenge

Add cancellation after payment but before shipment, with a simulated refund. Define what happens when shipping's result is unknown.
