---
name: Rent And Utilities Split Automation Planner
description: "Plans automated rent and utilities splitting for roommates: shares, due-date rhythm, proof of payment, and move-out rules."
author: Aryanmouli Cherupalli
---

# Rent And Utilities Split Automation Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans automated rent and utilities splitting for roommates: shares, due-date rhythm, proof of payment, and move-out rules.

## How to trigger this skill

**Command style**

- `/rent-and-utilities-split-automation-planner`
- `/rent-and-utilities-split-automation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Rent And Utilities Split Automation Planner for this"
- "Plans automated rent and utilities splitting for roommates: shares, due-date rhythm, proof of payment, and move-out rules."
- "Run /rent-and-utilities-split-automation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/rent-and-utilities-split-automation-planner help`
- "What does /rent-and-utilities-split-automation-planner do?"
- "Explain the Rent And Utilities Split Automation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. roommates and income differences if relevant
2. rent and utility amounts
3. who holds the lease and accounts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Agree split method: equal, by room size, or by income, in writing.
2. Set a monthly rhythm: collect before due date, one payer to landlord.
3. Keep proof: shared ledger with receipts for every bill.
4. Write move-out and late-share rules before anyone needs them.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RENT AND UTILITIES SPLIT AUTOMATION PLANNER RESULT
Split method agreement: <...>
Monthly collection rhythm: <...>
Proof ledger design: <...>
Move-out and late rules: <...>
```

## Honesty rules

- Agreements are written and signed by all; memory is not a payment system.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three roommates, rent $2,100, utilities about $240, one person on the lease.

Output:

```
RENT AND UTILITIES SPLIT AUTOMATION PLANNER RESULT
Split method agreement: Rent by room size 800, 700, 600; utilities equal thirds
Monthly collection rhythm: Shares collected by the 28th, landlord paid on the 1st
Proof ledger design: Shared sheet with bill photos and paid marks
Move-out and late rules: 60 day notice, deposit return timeline, late share fee agreed
```
