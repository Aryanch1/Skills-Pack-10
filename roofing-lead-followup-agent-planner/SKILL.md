---
name: Roofing Lead Followup Agent Planner
description: "Plans an AI followup agent for roofing leads: speed to first reply, photo request, inspection booking, and storm-season surge rules."
author: Aryanmouli Cherupalli
---

# Roofing Lead Followup Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans an AI followup agent for roofing leads: speed to first reply, photo request, inspection booking, and storm-season surge rules.

## How to trigger this skill

**Command style**

- `/roofing-lead-followup-agent-planner`
- `/roofing-lead-followup-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Roofing Lead Followup Agent Planner for this"
- "Plans an AI followup agent for roofing leads: speed to first reply, photo request, inspection booking, and storm-season surge rules."
- "Run /roofing-lead-followup-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/roofing-lead-followup-agent-planner help`
- "What does /roofing-lead-followup-agent-planner do?"
- "Explain the Roofing Lead Followup Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. how roofing leads arrive today
2. service area and crew capacity
3. what a booked inspection needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set the first-reply target in minutes and the exact opening message.
2. Script the photo and address request so estimates start informed.
3. Define booking rules: inspection windows, reminders, and no-show recovery.
4. Add surge mode for storm weeks: triage leaks first, queue cosmetic work honestly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROOFING LEAD FOLLOWUP AGENT PLANNER RESULT
First reply system: <...>
Photo and info request: <...>
Inspection booking rules: <...>
Storm surge mode: <...>
```

## Honesty rules

- Never promise a price or repair date before an inspection; urgency never becomes pressure selling.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Leads from web form and calls, two crews, inspections need address, photos, and roof age if known.

Output:

```
ROOFING LEAD FOLLOWUP AGENT PLANNER RESULT
First reply system: Reply within 5 minutes in business hours with a named human handoff
Photo and info request: Ask for address, leak location, and three photos from ground level only
Inspection booking rules: Two windows offered, reminder day before, one free reschedule
Storm surge mode: Active leaks triaged same day, other leads get honest wait times
```
