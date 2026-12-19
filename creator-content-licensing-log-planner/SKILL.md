---
name: Creator Content Licensing Log Planner
description: "Plans a content licensing log: where content is licensed, usage windows, expiry alerts, and renewal pricing notes."
author: Aryanmouli Cherupalli
---

# Creator Content Licensing Log Planner

Author: Aryanmouli Cherupalli

Theme: Creator Deal and Audience Business

Plans a content licensing log: where content is licensed, usage windows, expiry alerts, and renewal pricing notes.

## How to trigger this skill

**Command style**

- `/creator-content-licensing-log-planner`
- `/creator-content-licensing-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Content Licensing Log Planner for this"
- "Plans a content licensing log: where content is licensed, usage windows, expiry alerts, and renewal pricing notes."
- "Run /creator-content-licensing-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-content-licensing-log-planner help`
- "What does /creator-content-licensing-log-planner do?"
- "Explain the Creator Content Licensing Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. content types you license
2. brands currently using your content
3. standard usage windows

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Log per license: asset, brand, channels, territory, start and end dates.
2. Set expiry alerts 14 days before usage must stop or renew.
3. Note renewal terms and rate changes per brand.
4. Add a takedown step for expired usage still running.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR CONTENT LICENSING LOG PLANNER RESULT
License log fields: <...>
Expiry alert system: <...>
Renewal notes: <...>
Expired usage process: <...>
```

## Honesty rules

- Licenses are honored as written; expired usage gets a polite, documented notice.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Reels licensed to three brands, windows 30 to 90 days, one expiry was missed last quarter.

Output:

```
CREATOR CONTENT LICENSING LOG PLANNER RESULT
License log fields: Asset link, brand, channels, territory, start, end, fee
Expiry alert system: Alert 14 days and 2 days before each window ends
Renewal notes: Renewal rate and contact per brand recorded at signing
Expired usage process: Screenshot, polite notice, renewal offer, escalation date
```
