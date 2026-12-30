# 16. Ticket Number Allocator

Build an API that hands out unique ticket numbers to busy desks. It helps a fair run two entry gates without giving two visitors the same number.

**Time:** about 8–12 hours

Before you start, you should know how to run two copies of a server on different ports, share one database between them, and send requests at the same time.

## What to build

- There is one sequence, `gate`, whose first number is 100. `POST /sequences/gate/tickets` takes `requestId` and `worker` and returns `201` with both and a `number`. Other sequence names return `404`. Blank fields return `400` and use no number.
- Every number is issued at most once, even across both server copies.
- Repeating a successful `requestId` with the same `worker` returns `200` with the same ticket. A different `worker` returns `409`. Copies that arrive together use only one number.
- Allocation has two steps: reserve a number, then save the ticket. A reserved number is never reused, even if saving fails.
- To test failure, a new request with header `X-Fail: yes` reserves a number, creates no ticket and returns `500`. Its `requestId` may be tried again and gets a new number.
- `GET /sequences/gate` returns `200` with `next`, `issued` (ticket count) and `skipped` (reserved numbers that failed).
- Keep tickets, skipped numbers and the next number after a restart.

## Sample requests

| Request IDs | Worker | Server port |
| :--- | ---: | ---: |
| `a-1` to `a-20` | `a` | 8001 |
| `b-1` to `b-20` | `b` | 8002 |

You may choose other ports.

## Build and check

1. Allocate together. Start both copies with empty storage. Send all 40 requests at once. All return `201`, and the numbers are exactly 100–139, in any order.
2. Restart and repeat. Restart both copies. Send `a-21` for worker `a` and get 140. Send `a-1` again and get `200` with its first number. Send `a-1` with worker `b` and get `409`.
3. Fail on purpose. Send `fail-1` for worker `a` with `X-Fail: yes` and get `500`. The sequence shows `next` 142, `issued` 41 and `skipped` `[141]`. Send `fail-1` again without the header and get `201` with 142.
4. Check duplicates. Send `c-1` for worker `c` 10 times at once, five to each port. One reply is `201`, nine are `200`, and all show 143. A blank worker returns `400`, and `/sequences/vip/tickets` returns `404`. Finally, `next` is 144, `issued` is 43 and `skipped` is `[141]`.

## Hints

- Reading the last number and then adding one in your code is not safe. Let shared storage do it in one step.
- A lock inside one server cannot see the other server.

## Extra challenge

Give each event its own sequence with its own starting number.
