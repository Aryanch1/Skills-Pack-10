---
name: Emergency Fund Milestone Planner
description: "Plans emergency fund milestones: starter buffer, one month, three months, with account choice and refill rules."
author: Aryanmouli Cherupalli
---

# Emergency Fund Milestone Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans emergency fund milestones: starter buffer, one month, three months, with account choice and refill rules.

## How to trigger this skill

**Command style**

- `/emergency-fund-milestone-planner`
- `/emergency-fund-milestone-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Emergency Fund Milestone Planner for this"
- "Plans emergency fund milestones: starter buffer, one month, three months, with account choice and refill rules."
- "Run /emergency-fund-milestone-planner on my details"

**Help style** - hear what this skill does without running it:

- `/emergency-fund-milestone-planner help`
- "What does /emergency-fund-milestone-planner do?"
- "Explain the Emergency Fund Milestone Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. monthly essential expenses
2. current savings
3. income stability

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Calculate essential monthly expenses honestly, not total spending.
2. Set milestones: $1,000 starter, one month, three months, six if income varies.
3. Choose a separate high-access savings account, not investing.
4. Write refill rules after any withdrawal and what counts as emergency.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EMERGENCY FUND MILESTONE PLANNER RESULT
Essential expenses total: <...>
Milestone ladder: <...>
Account choice: <...>
Refill and use rules: <...>
```

## Honesty rules

- Emergency funds are for emergencies defined in advance, not sales or holidays.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Essentials $2,600 monthly, savings $700, salaried job stable, one income household.

Output:

```
EMERGENCY FUND MILESTONE PLANNER RESULT
Essential expenses total: $2,600 covering housing, food, transport, insurance, minimums
Milestone ladder: $1,000 starter, then $2,600 one month, then $7,800 three months
Account choice: Separate savings account, instant access, no card attached
Refill and use rules: Job loss, urgent repair, medical; refill before extra investing
```
