---
name: Bank Fee Refund Request Planner
description: "Plans a bank fee refund request: fee facts, account history, polite script, and prevention setup."
author: Aryanmouli Cherupalli
---

# Bank Fee Refund Request Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans a bank fee refund request: fee facts, account history, polite script, and prevention setup.

## How to trigger this skill

**Command style**

- `/bank-fee-refund-request-planner`
- `/bank-fee-refund-request-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Bank Fee Refund Request Planner for this"
- "Plans a bank fee refund request: fee facts, account history, polite script, and prevention setup."
- "Run /bank-fee-refund-request-planner on my details"

**Help style** - hear what this skill does without running it:

- `/bank-fee-refund-request-planner help`
- "What does /bank-fee-refund-request-planner do?"
- "Explain the Bank Fee Refund Request Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. fee type, amount, and date
2. account history and balances
3. what caused the fee

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Gather facts: fee, date, balance before and after, first occurrence or repeat.
2. Write a polite script: loyalty, cause, one-time request, prevention step.
3. Choose channel: secure message, branch, or phone with reference number.
4. Set prevention: alerts, buffer, overdraft settings reviewed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BANK FEE REFUND REQUEST PLANNER RESULT
Fee facts summary: <...>
Refund request script: <...>
Channel and reference plan: <...>
Prevention setup: <...>
```

## Honesty rules

- Requests are honest about cause; threatening to close accounts you will keep backfires.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Overdraft fee $35, first in three years, caused by a delayed paycheck deposit.

Output:

```
BANK FEE REFUND REQUEST PLANNER RESULT
Fee facts summary: $35 overdraft, first in three years, paycheck deposit delayed a day
Refund request script: Longtime customer, cause explained, one-time courtesy request
Channel and reference plan: Secure message first, save reference number
Prevention setup: Low balance alert at $200, small buffer kept in checking
```
