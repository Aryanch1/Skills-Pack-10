---
name: Home Air Quality Improvement Planner
description: "Plans home air quality improvements: source control, ventilation habits, filter rhythm, and humidity balance."
author: Aryanmouli Cherupalli
---

# Home Air Quality Improvement Planner

Author: Aryanmouli Cherupalli

Theme: Health Home and Family Routines

Plans home air quality improvements: source control, ventilation habits, filter rhythm, and humidity balance.

## How to trigger this skill

**Command style**

- `/home-air-quality-improvement-planner`
- `/home-air-quality-improvement-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Air Quality Improvement Planner for this"
- "Plans home air quality improvements: source control, ventilation habits, filter rhythm, and humidity balance."
- "Run /home-air-quality-improvement-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-air-quality-improvement-planner help`
- "What does /home-air-quality-improvement-planner do?"
- "Explain the Home Air Quality Improvement Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and cooking fuel
2. allergies or sensitivities in general
3. current ventilation and filters

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List indoor sources: cooking, candles, cleaning products, dust reservoirs.
2. Build ventilation habits: extractor use, window rhythm, bathroom fan.
3. Set filter replacement and cleaning rhythm by type.
4. Balance humidity: too dry and too damp both cause problems.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME AIR QUALITY IMPROVEMENT PLANNER RESULT
Source inventory: <...>
Ventilation habits: <...>
Filter rhythm: <...>
Humidity balance: <...>
```

## Honesty rules

- Suspected mold, gas, or carbon monoxide issues need licensed professionals immediately.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Apartment, gas stove, dust sensitivity, bathroom fan works, no air purifier.

Output:

```
HOME AIR QUALITY IMPROVEMENT PLANNER RESULT
Source inventory: Gas cooking, scented candles, dusty rugs, cleaning sprays
Ventilation habits: Extractor on while cooking, windows 10 minutes morning and evening
Filter rhythm: Extractor filter monthly wash, vacuum with sealed filtration weekly
Humidity balance: Bathroom fan after showers, dry laundry near open window
```
