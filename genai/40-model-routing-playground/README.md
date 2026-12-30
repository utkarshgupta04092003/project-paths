# 40. Model Routing Playground

Build a playground that routes (sends) each task to one of two models by a written rule. It helps a developer compare quality, time, and cost before choosing.

**Time:** about 9–12 hours

Before you start, you should know how to call a model with a time limit, check named fields, and count words. Use any two local or hosted models, or two settings of one model.

## What to build

- Offer three policies: all `small`, all `large`, and `routed` (`extract` goes to small, `summary` to large). Reject other task types without a call.
- For `extract`, require `order_id`, `items` (number), and `ship_day` (number or null), all matching the source. A `summary` is correct if it has at most 25 words, the kit count in digits, and "Friday".
- A reply that fails these checks counts as wrong, with no retry.
- If a model errors or times out, try the other once and record `fallback`. If both fail, record `failed`.
- Save each model used, result, time, and cost. Report correct count, total time, average time per task, cost, and fallbacks.
- Include fake models with chosen replies, times, and failures.

## Sample tasks

Generate 20 tasks for `i` from 1 to 10:

- `Ei` (extract): "Order T-{100+i} has {i+1} items and ships on day {i+10}." For E10 only, omit the shipping words, so `ship_day` is null.
- `Si` (summary): "Club {i} met today. Members agreed to buy {i+2} kits. The list is due Friday. Some also talked about the weather."

Fake models reply correctly except: small gets E7, S2, S5, S6, and S9 wrong; large gets only S6 wrong. A wrong extraction adds 1 to `items`; a wrong summary omits the kit count. Small takes 200 ms and costs 1 point per call. Large takes 900 ms and costs 5.

## Build and check

1. Run all three policies with fake models. Small: 15/20 correct, 4.0 s total, 200 ms average, 20 points. Large: 19/20, 18.0 s, 900 ms, 100 points. Routed: 18/20, 11.0 s, 550 ms, 60 points.
2. Make fake large fail at once, at no time or cost, and run `routed`. Expect 10 fallbacks, 15/20, 4.0 s, 20 points.
3. Make both fail: expect 20 failed, 0 correct. Feed the validator `ship_day: 20` for E10 and a 26-word summary for S1: both are wrong. Send type `translate`: no call.
4. Run the three policies on your real models. Record the numbers, which may differ, state your cost assumption, and name the policy you would choose.

## Hints

- Keep the routing rule in one small function, apart from the model calls.
- Pass timing and failures into the fake models so results do not depend on your computer.

## Extra challenge

Change the routing rule using tasks 1–5 of each type, then test it on tasks 6–10.
