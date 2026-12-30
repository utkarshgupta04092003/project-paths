# 07. Customer Reply Drafts

Build a tool that drafts answers to customer messages for a small, made-up shop. It helps shop staff reply faster, but a person must approve every draft.

**Time:** about 6–9 hours

Before you start, you should know how to check named fields from a language model, count days between two dates, and store a status. Choose any local or hosted model.

## What to build

- Take a message, its received date, and the policy. Ask for `outcome` (`eligible`, `not_eligible`, `need_info`, or `not_covered`), `delivery_date` (year-month-day or null), `missing` (from `order_number`, `delivery_date`, `item_condition`), `policy_ids`, and `draft` (at most 80 words).
- Check these in code. An order number in a draft must appear in the message. Reject `eligible` if the order number is missing or over 14 days have passed.
- If the policy does not answer, use `not_covered`, say staff will check, and flag it for review. If a needed detail is missing, ask for it.
- Show every draft as `waiting`. Only a person can mark it `approved`, and editing returns it to `waiting`.
- If a model reply fails a check, retry once, then flag the message for a manual reply.

## Sample policy

| ID | Rule |
| :--- | :--- |
| P1 | Returns are accepted up to 14 days after delivery. Day 14 still counts. |
| P2 | Returned items must be unused and in their original box. |
| P3 | Every return needs an order number, written as KS- and five digits. |
| P4 | Refunds go to the original payment method within 5 business days after the item reaches us. |

## Sample messages

| ID | Received | Message |
| :--- | ---: | :--- |
| M1 | 2026-06-17 | My mug set was delivered on June 10, 2026. It is unused and in its box. Can I return it? |
| M2 | 2026-06-17 | Order KS-48213. My lamp arrived on May 18, 2026. I want my money back. |
| M3 | 2026-06-17 | Do you ship to Nepal? |
| M4 | 2026-06-17 | Order KS-55019. I want to return a blender. It is unused and in its box. |
| M5 | 2026-06-17 | Order KS-60177. My kettle arrived on June 3, 2026. It is unused and in its box. Can I send it back? |

## Build and check

1. Draft M1 (7 days after delivery): expect `need_info`, missing only `order_number`. Draft M2 (30 days): expect `not_eligible`, P1 cited, and no promised refund.
2. Expect `not_covered` for M3, with no yes or no about shipping. M4 lacks only the delivery date. M5 is exactly 14 days, so it is `eligible`.
3. Feed your validator a made-up reply for M2 with `outcome: eligible`, and one for M1 that invents an order number. Check that both are rejected.
4. Approve one draft, then edit it. Check that it returns to `waiting` and no draft becomes approved on its own.

## Hints

- Let the model read the message. Let your code count the days.
- A correct policy ID does not mean the draft follows that rule. Read both.

## Extra challenge

Write the same draft in a friendly tone and a formal tone. Check that the facts and promises stay the same.
