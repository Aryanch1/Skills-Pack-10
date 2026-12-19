---
name: Caregiver Weekly Checkin Planner
description: "Plans a weekly caregiver check-in: health observations, appointments, supplies, and respite for the caregiver."
author: Aryanmouli Cherupalli
---

# Caregiver Weekly Checkin Planner

Author: Aryanmouli Cherupalli

Theme: Health Home and Family Routines

Plans a weekly caregiver check-in: health observations, appointments, supplies, and respite for the caregiver.

## How to trigger this skill

**Command style**

- `/caregiver-weekly-checkin-planner`
- `/caregiver-weekly-checkin-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Caregiver Weekly Checkin Planner for this"
- "Plans a weekly caregiver check-in: health observations, appointments, supplies, and respite for the caregiver."
- "Run /caregiver-weekly-checkin-planner on my details"

**Help style** - hear what this skill does without running it:

- `/caregiver-weekly-checkin-planner help`
- "What does /caregiver-weekly-checkin-planner do?"
- "Explain the Caregiver Weekly Checkin Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. who you care for in general terms
2. care team and appointments
3. your own support network

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Review the week: appetite, sleep, mobility, mood in plain notes.
2. List upcoming appointments with transport and questions ready.
3. Check supplies: medication organizer, hygiene, mobility aids.
4. Schedule caregiver respite like an appointment, not a reward.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAREGIVER WEEKLY CHECKIN PLANNER RESULT
Weekly observations: <...>
Appointments plan: <...>
Supplies check: <...>
Respite schedule: <...>
```

## Honesty rules

- Observations support professional care; new symptoms go to the care team promptly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Caring for a parent at home, weekly nurse visit, sibling helps some weekends.

Output:

```
CAREGIVER WEEKLY CHECKIN PLANNER RESULT
Weekly observations: Appetite steady, sleep broken twice, walking shorter distances noted
Appointments plan: Nurse Tuesday, doctor review monthly, questions list kept on fridge
Supplies check: Medication organizer filled Sunday, hygiene stock checked
Respite schedule: Sibling covers alternate Saturdays, caregiver walk daily protected
```
