---
name: Dental Recall Reminder Agent Planner
description: "Plans a dental recall reminder agent: due-patient segments, gentle message ladder, booking link flow, and privacy guardrails."
author: Aryanmouli Cherupalli
---

# Dental Recall Reminder Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans a dental recall reminder agent: due-patient segments, gentle message ladder, booking link flow, and privacy guardrails.

## How to trigger this skill

**Command style**

- `/dental-recall-reminder-agent-planner`
- `/dental-recall-reminder-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Dental Recall Reminder Agent Planner for this"
- "Plans a dental recall reminder agent: due-patient segments, gentle message ladder, booking link flow, and privacy guardrails."
- "Run /dental-recall-reminder-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/dental-recall-reminder-agent-planner help`
- "What does /dental-recall-reminder-agent-planner do?"
- "Explain the Dental Recall Reminder Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recall intervals by patient type
2. booking system and open slots
3. channels patients consented to

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Segment patients by due date and treatment type without exposing health detail in messages.
2. Write a three-step reminder ladder: friendly, helpful, final.
3. Make booking one tap with real open slots only.
4. Add privacy rules: no treatment details in texts, easy opt-out honored instantly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DENTAL RECALL REMINDER AGENT PLANNER RESULT
Recall segments: <...>
Reminder ladder: <...>
Booking flow: <...>
Privacy guardrails: <...>
```

## Honesty rules

- Messages never reveal treatment history; health details stay inside the clinic system.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Six month cleanings, slots open weekday mornings, patients consented to text reminders.

Output:

```
DENTAL RECALL REMINDER AGENT PLANNER RESULT
Recall segments: Due this month, overdue 1 to 3 months, overdue over 3 months
Reminder ladder: Friendly note, helpful note with morning slots, final gentle note
Booking flow: One tap to real open morning slots, confirmation sent immediately
Privacy guardrails: Text says checkup due only, opt-out stops all reminders
```
