---
name: Bakery Preorder Agent Planner
description: "Plans a bakery preorder agent: cutoff times, capacity per item, pickup windows, and sold-out honesty."
author: Aryanmouli Cherupalli
---

# Bakery Preorder Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans a bakery preorder agent: cutoff times, capacity per item, pickup windows, and sold-out honesty.

## How to trigger this skill

**Command style**

- `/bakery-preorder-agent-planner`
- `/bakery-preorder-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Bakery Preorder Agent Planner for this"
- "Plans a bakery preorder agent: cutoff times, capacity per item, pickup windows, and sold-out honesty."
- "Run /bakery-preorder-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/bakery-preorder-agent-planner help`
- "What does /bakery-preorder-agent-planner do?"
- "Explain the Bakery Preorder Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. menu items open for preorder
2. daily baking capacity
3. pickup windows and payment timing

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set order cutoffs per item based on bake schedule.
2. Cap preorders at real capacity with a waitlist for cancellations.
3. Assign pickup windows to spread the morning rush.
4. Write sold-out and substitution messages that offer real alternatives.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BAKERY PREORDER AGENT PLANNER RESULT
Cutoff times: <...>
Capacity caps: <...>
Pickup windows: <...>
Sold-out messaging: <...>
```

## Honesty rules

- Never accept preorders beyond baking capacity; a sold-out truth beats a disappointed pickup.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sourdough 40 loaves daily, cakes need 48 hours, pickup 8am to noon, pay at pickup.

Output:

```
BAKERY PREORDER AGENT PLANNER RESULT
Cutoff times: Sourdough by 6pm prior day, cakes 48 hours ahead
Capacity caps: 40 loaves maximum, waitlist opens at cap
Pickup windows: 30 minute windows from 8am to noon, chosen at order
Sold-out messaging: Honest sold-out note plus nearest alternative bake day
```
