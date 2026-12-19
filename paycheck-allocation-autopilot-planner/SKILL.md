---
name: Paycheck Allocation Autopilot Planner
description: "Plans automatic paycheck allocation: bills, savings, investing, and spending buckets with percentages that fit real income."
author: Aryanmouli Cherupalli
---

# Paycheck Allocation Autopilot Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans automatic paycheck allocation: bills, savings, investing, and spending buckets with percentages that fit real income.

## How to trigger this skill

**Command style**

- `/paycheck-allocation-autopilot-planner`
- `/paycheck-allocation-autopilot-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Paycheck Allocation Autopilot Planner for this"
- "Plans automatic paycheck allocation: bills, savings, investing, and spending buckets with percentages that fit real income."
- "Run /paycheck-allocation-autopilot-planner on my details"

**Help style** - hear what this skill does without running it:

- `/paycheck-allocation-autopilot-planner help`
- "What does /paycheck-allocation-autopilot-planner do?"
- "Explain the Paycheck Allocation Autopilot Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. pay amount and frequency
2. fixed bills total
3. savings or debt goals

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List fixed bills and their due dates against pay dates.
2. Assign percentages to bills, savings, debt, and spending.
3. Automate transfers on payday, bills account funded first.
4. Add a monthly true-up for irregular income or expenses.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PAYCHECK ALLOCATION AUTOPILOT PLANNER RESULT
Bill timing map: <...>
Allocation percentages: <...>
Automation steps: <...>
Monthly true-up: <...>
```

## Honesty rules

- Percentages must survive a bad month; plans show what flexes first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Paid $2,400 biweekly, fixed bills $1,900 monthly, goal emergency fund then card debt.

Output:

```
PAYCHECK ALLOCATION AUTOPILOT PLANNER RESULT
Bill timing map: Rent and utilities aligned to first paycheck, subscriptions to second
Allocation percentages: Bills 45 percent, savings 15, debt 15, spending 25
Automation steps: Payday transfers to bills, savings, and debt accounts in order
Monthly true-up: Sweep leftover spending to debt, adjust for irregular bills
```
