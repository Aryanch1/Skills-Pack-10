---
name: Credit Card Rewards Maximizer Planner
description: "Plans credit card rewards use: category mapping, annual fee break-even, redemption value, and debt guardrails."
author: Aryanmouli Cherupalli
---

# Credit Card Rewards Maximizer Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans credit card rewards use: category mapping, annual fee break-even, redemption value, and debt guardrails.

## How to trigger this skill

**Command style**

- `/credit-card-rewards-maximizer-planner`
- `/credit-card-rewards-maximizer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Credit Card Rewards Maximizer Planner for this"
- "Plans credit card rewards use: category mapping, annual fee break-even, redemption value, and debt guardrails."
- "Run /credit-card-rewards-maximizer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/credit-card-rewards-maximizer-planner help`
- "What does /credit-card-rewards-maximizer-planner do?"
- "Explain the Credit Card Rewards Maximizer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. cards held and reward rates
2. monthly spending by category
3. annual fees and credits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each spending category to the best card you already hold.
2. Check each annual fee against rewards actually earned.
3. Value redemptions honestly: cash versus points at real rates.
4. Set guardrails: pay in full, never spend extra for points.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREDIT CARD REWARDS MAXIMIZER PLANNER RESULT
Category to card map: <...>
Annual fee check: <...>
Redemption value notes: <...>
Debt guardrails: <...>
```

## Honesty rules

- Rewards never justify interest charges or extra spending; full payment is the rule.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two cards: 3 percent groceries, 2 percent everything else, one $95 annual fee, spend $1,800 monthly.

Output:

```
CREDIT CARD REWARDS MAXIMIZER PLANNER RESULT
Category to card map: Groceries on 3 percent card, all else on 2 percent card
Annual fee check: $95 fee needs about $3,200 yearly grocery spend to break even
Redemption value notes: Cash back at face value, points only above 1 cent each
Debt guardrails: Autopay full balance, points never a reason to buy
```
