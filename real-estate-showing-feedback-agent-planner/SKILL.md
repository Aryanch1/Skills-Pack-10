---
name: Real Estate Showing Feedback Agent Planner
description: "Plans showing feedback collection for agents: same-day asks, structured questions, seller summary, and follow-up routing."
author: Aryanmouli Cherupalli
---

# Real Estate Showing Feedback Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans showing feedback collection for agents: same-day asks, structured questions, seller summary, and follow-up routing.

## How to trigger this skill

**Command style**

- `/real-estate-showing-feedback-agent-planner`
- `/real-estate-showing-feedback-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Real Estate Showing Feedback Agent Planner for this"
- "Plans showing feedback collection for agents: same-day asks, structured questions, seller summary, and follow-up routing."
- "Run /real-estate-showing-feedback-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/real-estate-showing-feedback-agent-planner help`
- "What does /real-estate-showing-feedback-agent-planner do?"
- "Explain the Real Estate Showing Feedback Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. listing type and showing volume
2. feedback questions sellers want
3. how offers and interest are handled

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Ask for feedback within hours while the showing is fresh.
2. Structure questions: price feel, condition, buyer interest level, objections.
3. Summarize weekly for sellers with themes, not cherry-picked praise.
4. Route hot interest to the listing agent immediately with context.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REAL ESTATE SHOWING FEEDBACK AGENT PLANNER RESULT
Feedback timing: <...>
Structured questions: <...>
Seller summary format: <...>
Hot interest routing: <...>
```

## Honesty rules

- Feedback is reported as given; softening criticism to please a seller helps nobody.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Single family listings, about 10 showings weekly, sellers want price and condition feedback.

Output:

```
REAL ESTATE SHOWING FEEDBACK AGENT PLANNER RESULT
Feedback timing: Request sent same evening, one reminder next morning
Structured questions: Price feel, condition notes, interest level, main objection
Seller summary format: Weekly themes with counts and two verbatim comments
Hot interest routing: Strong interest alerts the agent within the hour
```
