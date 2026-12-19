---
name: Landscaping Quote Request Agent Planner
description: "Plans a quote-request agent for landscapers: property questions, photo checklist, seasonal service menu, and visit scheduling."
author: Aryanmouli Cherupalli
---

# Landscaping Quote Request Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans a quote-request agent for landscapers: property questions, photo checklist, seasonal service menu, and visit scheduling.

## How to trigger this skill

**Command style**

- `/landscaping-quote-request-agent-planner`
- `/landscaping-quote-request-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Landscaping Quote Request Agent Planner for this"
- "Plans a quote-request agent for landscapers: property questions, photo checklist, seasonal service menu, and visit scheduling."
- "Run /landscaping-quote-request-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/landscaping-quote-request-agent-planner help`
- "What does /landscaping-quote-request-agent-planner do?"
- "Explain the Landscaping Quote Request Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. services offered by season
2. service area and minimum job size
3. how quotes are priced today

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build the intake questions per service: lawn, cleanup, planting, hardscaping.
2. Write a photo checklist customers can finish in two minutes.
3. Set minimums and travel limits politely upfront.
4. Schedule site visits in route-friendly clusters by neighborhood.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LANDSCAPING QUOTE REQUEST AGENT PLANNER RESULT
Intake questions by service: <...>
Customer photo checklist: <...>
Minimums and area limits: <...>
Visit scheduling rules: <...>
```

## Honesty rules

- Quotes stay ranges until a site visit; never lock a price from photos alone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Services: mowing, spring cleanup, planting. Area within 15 miles, minimum job $150, quotes after visit.

Output:

```
LANDSCAPING QUOTE REQUEST AGENT PLANNER RESULT
Intake questions by service: Lawn size and frequency, cleanup scope, planting beds and sun
Customer photo checklist: Front, back, problem areas, gate access width
Minimums and area limits: $150 minimum and 15 mile area stated before booking
Visit scheduling rules: Visits clustered by neighborhood on two afternoons weekly
```
