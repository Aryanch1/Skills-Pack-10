---
name: HVAC Seasonal Tuneup Agent Planner
description: "Plans an HVAC tuneup campaign agent: seasonal timing, past-customer segments, booking windows, and emergency separation."
author: Aryanmouli Cherupalli
---

# HVAC Seasonal Tuneup Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans an HVAC tuneup campaign agent: seasonal timing, past-customer segments, booking windows, and emergency separation.

## How to trigger this skill

**Command style**

- `/hvac-seasonal-tuneup-agent-planner`
- `/hvac-seasonal-tuneup-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use HVAC Seasonal Tuneup Agent Planner for this"
- "Plans an HVAC tuneup campaign agent: seasonal timing, past-customer segments, booking windows, and emergency separation."
- "Run /hvac-seasonal-tuneup-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/hvac-seasonal-tuneup-agent-planner help`
- "What does /hvac-seasonal-tuneup-agent-planner do?"
- "Explain the HVAC Seasonal Tuneup Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. customer base and system ages
2. tuneup offer and price
3. technician capacity per week

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Time campaigns before peak heat and peak cold, not during breakdown chaos.
2. Segment by system age and last service date.
3. Book tuneups into route clusters with reminder and reschedule flow.
4. Keep emergency repairs on a separate fast lane with human dispatch.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HVAC SEASONAL TUNEUP AGENT PLANNER RESULT
Campaign timing: <...>
Customer segments: <...>
Booking and routing: <...>
Emergency separation: <...>
```

## Honesty rules

- Tuneup marketing never delays emergency help; savings claims need a source or stay out.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 800 past customers, tuneup $99, four technicians, summer peak starts June.

Output:

```
HVAC SEASONAL TUNEUP AGENT PLANNER RESULT
Campaign timing: Spring campaign in April, autumn campaign in September
Customer segments: Systems over 8 years first, then no service in 18 months
Booking and routing: Neighborhood clusters, reminders, one-tap reschedule
Emergency separation: No-heat and no-cool calls go straight to human dispatch
```
