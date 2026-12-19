---
name: Sleep Wind Down Routine Planner
description: "Plans an evening wind-down routine: screen cutoff, light dimming, next-day prep, and a racing-mind notebook."
author: Aryanmouli Cherupalli
---

# Sleep Wind Down Routine Planner

Author: Aryanmouli Cherupalli

Theme: Health Home and Family Routines

Plans an evening wind-down routine: screen cutoff, light dimming, next-day prep, and a racing-mind notebook.

## How to trigger this skill

**Command style**

- `/sleep-wind-down-routine-planner`
- `/sleep-wind-down-routine-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sleep Wind Down Routine Planner for this"
- "Plans an evening wind-down routine: screen cutoff, light dimming, next-day prep, and a racing-mind notebook."
- "Run /sleep-wind-down-routine-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sleep-wind-down-routine-planner help`
- "What does /sleep-wind-down-routine-planner do?"
- "Explain the Sleep Wind Down Routine Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target bedtime and wake time
2. evening habits today
3. household constraints

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Work backward from bedtime to set the wind-down start.
2. Sequence: dim lights, screens off or filtered, shower, prep tomorrow.
3. Add a notebook dump for racing thoughts and tomorrow tasks.
4. Protect consistency: same order nightly, weekends within an hour.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SLEEP WIND DOWN ROUTINE PLANNER RESULT
Wind-down timeline: <...>
Evening sequence: <...>
Mind dump method: <...>
Consistency rules: <...>
```

## Honesty rules

- Persistent sleep problems deserve a clinician; routines support, not replace, care.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bedtime target 11pm, wake 6:30am, phone scrolling in bed, partner watches late TV.

Output:

```
SLEEP WIND DOWN ROUTINE PLANNER RESULT
Wind-down timeline: Start 10pm, lights dim, in bed 11pm
Evening sequence: Prep clothes and bag, shower, read paper book, phone charges outside bedroom
Mind dump method: Notebook by bed for tomorrow list, closed after writing
Consistency rules: Same order nightly, weekend bedtime within one hour
```
