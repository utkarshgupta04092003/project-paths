# 07. Customer Reply Drafts

Before you start, you should know how to send a request to a language model and check its response. Use any model that can handle the sample inputs.

## What to build

Draft responses from a sample policy and ask a person to approve each draft.

## Sample setup

Use a fake shop policy that gives customers 14 days for a return and asks for an order number.

## Build and check

1. Ask for a draft reply to a return after seven days. It should explain the next step and ask for the missing number.
2. Ask about a return after 30 days. Check that the draft does not promise a refund outside the policy.
3. Give a question the sample policy cannot answer. Flag it for review. Keep every draft waiting for a person to approve it.

## Hints

- Ask the model to show which policy line supports the reply.

## Extra challenge

Compare drafts for the same case written in two tones.
