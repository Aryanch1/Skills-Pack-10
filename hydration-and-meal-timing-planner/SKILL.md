---
name: Hydration And Meal Timing Planner
description: "Plans hydration and meal timing around a workday: bottle anchors, meal windows, caffeine cutoff, and travel days."
author: Aryanmouli Cherupalli
---

# Hydration And Meal Timing Planner

Author: Aryanmouli Cherupalli

Theme: Health Home and Family Routines

Plans hydration and meal timing around a workday: bottle anchors, meal windows, caffeine cutoff, and travel days.

## How to trigger this skill

**Command style**

- `/hydration-and-meal-timing-planner`
- `/hydration-and-meal-timing-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Hydration And Meal Timing Planner for this"
- "Plans hydration and meal timing around a workday: bottle anchors, meal windows, caffeine cutoff, and travel days."
- "Run /hydration-and-meal-timing-planner on my details"

**Help style** - hear what this skill does without running it:

- `/hydration-and-meal-timing-planner help`
- "What does /hydration-and-meal-timing-planner do?"
- "Explain the Hydration And Meal Timing Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. work schedule and commute
2. meal preferences and restrictions
3. caffeine habits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Anchor water to existing habits: wake, meals, breaks.
2. Set meal windows that prevent long hungry gaps.
3. Place caffeine cutoff to protect sleep.
4. Write travel and meeting-heavy day variants.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HYDRATION AND MEAL TIMING PLANNER RESULT
Hydration anchors: <...>
Meal windows: <...>
Caffeine cutoff: <...>
Busy day variant: <...>
```

## Honesty rules

- Hydration needs vary with health and medication; medical guidance wins over general plans.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Office 9 to 6, skips breakfast, coffee at 4pm, dinner late at 9pm.

Output:

```
HYDRATION AND MEAL TIMING PLANNER RESULT
Hydration anchors: Glass on waking, bottle refilled at lunch and 4pm break
Meal windows: Small breakfast, lunch 1pm, snack 4:30pm, dinner by 8pm
Caffeine cutoff: Last coffee by 2pm, herbal tea after
Busy day variant: Packed snack and bottle in bag, meal windows shift not vanish
```
