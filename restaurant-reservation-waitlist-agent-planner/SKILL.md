---
name: Restaurant Reservation Waitlist Agent Planner
description: "Plans a reservation and waitlist agent for a restaurant: booking rules, wait-time honesty, no-show handling, and large-party routing."
author: Aryanmouli Cherupalli
---

# Restaurant Reservation Waitlist Agent Planner

Author: Aryanmouli Cherupalli

Theme: Local Business AI Growth Agents

Plans a reservation and waitlist agent for a restaurant: booking rules, wait-time honesty, no-show handling, and large-party routing.

## How to trigger this skill

**Command style**

- `/restaurant-reservation-waitlist-agent-planner`
- `/restaurant-reservation-waitlist-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Restaurant Reservation Waitlist Agent Planner for this"
- "Plans a reservation and waitlist agent for a restaurant: booking rules, wait-time honesty, no-show handling, and large-party routing."
- "Run /restaurant-reservation-waitlist-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/restaurant-reservation-waitlist-agent-planner help`
- "What does /restaurant-reservation-waitlist-agent-planner do?"
- "Explain the Restaurant Reservation Waitlist Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. covers, tables, and peak hours
2. reservation policy today
3. party sizes needing human approval

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write booking rules: party limits, hold time, and confirmation message.
2. Design waitlist updates with honest ranges, never fake precision.
3. Set no-show handling: grace period, reminder timing, repeat no-show policy.
4. Route large parties and events to a human with a summary brief.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESTAURANT RESERVATION WAITLIST AGENT PLANNER RESULT
Booking rules: <...>
Waitlist update system: <...>
No-show handling: <...>
Large party routing: <...>
```

## Honesty rules

- Wait times are estimates labeled as estimates; never overbook hoping for no-shows without telling guests.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 60 seats, peak Friday to Sunday, parties over 8 need manager approval, 15 minute grace today.

Output:

```
RESTAURANT RESERVATION WAITLIST AGENT PLANNER RESULT
Booking rules: Parties up to 8 auto-booked, table held 15 minutes past booking time
Waitlist update system: Position plus honest range, updated every 15 minutes
No-show handling: Reminder 2 hours before, grace 15 minutes, repeat no-shows asked to prepay
Large party routing: Parties over 8 summarized for the manager with date, size, and occasion
```
