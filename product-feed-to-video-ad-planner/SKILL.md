---
name: Product Feed To Video Ad Planner
description: "Plans video ads generated from a product feed: template rules, price and stock sync, and stale-ad kill switches."
author: Aryanmouli Cherupalli
---

# Product Feed To Video Ad Planner

Author: Aryanmouli Cherupalli

Theme: AI Video Production Systems

Plans video ads generated from a product feed: template rules, price and stock sync, and stale-ad kill switches.

## How to trigger this skill

**Command style**

- `/product-feed-to-video-ad-planner`
- `/product-feed-to-video-ad-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Product Feed To Video Ad Planner for this"
- "Plans video ads generated from a product feed: template rules, price and stock sync, and stale-ad kill switches."
- "Run /product-feed-to-video-ad-planner on my details"

**Help style** - hear what this skill does without running it:

- `/product-feed-to-video-ad-planner help`
- "What does /product-feed-to-video-ad-planner do?"
- "Explain the Product Feed To Video Ad Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product feed fields available
2. ad platforms and formats
3. how often prices or stock change

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick feed fields that must appear: name, price, key benefit, image.
2. Design one template with safe zones for price and logo.
3. Set sync rhythm and a kill switch when stock hits zero.
4. Add approval sampling: humans review a slice of generated ads weekly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRODUCT FEED TO VIDEO AD PLANNER RESULT
Feed fields used: <...>
Ad template rules: <...>
Sync and kill switch: <...>
Human review sampling: <...>
```

## Honesty rules

- An ad showing a wrong price or sold-out item stops immediately, no exceptions.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Feed has name, price, image, stock. Ads on Meta and TikTok, prices change weekly.

Output:

```
PRODUCT FEED TO VIDEO AD PLANNER RESULT
Feed fields used: Name, current price, hero image, one benefit line
Ad template rules: Price bottom left in safe zone, logo top right, captions center
Sync and kill switch: Daily sync, zero stock pauses the ad within the hour
Human review sampling: Ten generated ads reviewed by a person every week
```
