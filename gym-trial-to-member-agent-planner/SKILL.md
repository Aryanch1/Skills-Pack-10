---
name: Gym Trial To Member Agent Planner
description: "Plans a gym trial conversion agent: trial booking, first-visit welcome, follow-up rhythm, and honest membership offers."
author: Aryanmouli Cherupalli
---

# Gym Trial To Member Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans a gym trial conversion agent: trial booking, first-visit welcome, follow-up rhythm, and honest membership offers.

## How to trigger this skill

**Command style**

- `/gym-trial-to-member-agent-planner`
- `/gym-trial-to-member-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Gym Trial To Member Agent Planner for this"
- "Plans a gym trial conversion agent: trial booking, first-visit welcome, follow-up rhythm, and honest membership offers."
- "Run /gym-trial-to-member-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/gym-trial-to-member-agent-planner help`
- "What does /gym-trial-to-member-agent-planner do?"
- "Explain the Gym Trial To Member Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. trial offer details
2. class schedule and capacity
3. membership options and prices

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Book trials into classes with real capacity, never overfill.
2. Write the first-visit welcome: where to park, what to bring, who greets them.
3. Set follow-up rhythm: same evening, day three, trial end, then stop.
4. Present membership options plainly with total cost and cancel terms.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
GYM TRIAL TO MEMBER AGENT PLANNER RESULT
Trial booking rules: <...>
First visit welcome: <...>
Follow-up rhythm: <...>
Membership offer format: <...>
```

## Honesty rules

- No pressure tactics or hidden fees; cancel terms are stated before anyone joins.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Free week trial, classes cap 20, memberships $39 monthly or $390 yearly, cancel anytime.

Output:

```
GYM TRIAL TO MEMBER AGENT PLANNER RESULT
Trial booking rules: Trial spots capped per class, waitlist offered when full
First visit welcome: Parking, bring water and towel, coach greeting by name
Follow-up rhythm: Same evening thanks, day three check-in, final day offer, then stop
Membership offer format: $39 monthly or $390 yearly, cancel anytime, no joining fee hidden
```
