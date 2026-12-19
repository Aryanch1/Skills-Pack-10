---
name: Student Loan Payoff Scenario Planner
description: "Plans student loan payoff scenarios: minimum versus extra payments, interest saved, and forgiveness checks to verify."
author: Aryanmouli Cherupalli
---

# Student Loan Payoff Scenario Planner

Author: Aryanmouli Cherupalli

Theme: Personal Finance Automation

Plans student loan payoff scenarios: minimum versus extra payments, interest saved, and forgiveness checks to verify.

## How to trigger this skill

**Command style**

- `/student-loan-payoff-scenario-planner`
- `/student-loan-payoff-scenario-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Student Loan Payoff Scenario Planner for this"
- "Plans student loan payoff scenarios: minimum versus extra payments, interest saved, and forgiveness checks to verify."
- "Run /student-loan-payoff-scenario-planner on my details"

**Help style** - hear what this skill does without running it:

- `/student-loan-payoff-scenario-planner help`
- "What does /student-loan-payoff-scenario-planner do?"
- "Explain the Student Loan Payoff Scenario Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. loan balances and rates
2. monthly payment capacity
3. employment type for forgiveness programs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List loans by balance, rate, and minimum payment.
2. Model extra payment scenarios and interest saved with math shown.
3. Flag forgiveness or income-driven options to verify officially.
4. Pick a target order: highest rate first or smallest balance for momentum.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
STUDENT LOAN PAYOFF SCENARIO PLANNER RESULT
Loan inventory: <...>
Extra payment scenarios: <...>
Options to verify officially: <...>
Payoff order choice: <...>
```

## Honesty rules

- Scenario math is educational, not financial advice; program rules must be checked with official sources.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two loans: $12,000 at 5 percent, $6,000 at 7 percent. Can pay $150 extra monthly. Private sector job.

Output:

```
STUDENT LOAN PAYOFF SCENARIO PLANNER RESULT
Loan inventory: $12,000 at 5 percent, $6,000 at 7 percent, minimums listed
Extra payment scenarios: $150 extra to the 7 percent loan first, interest saved shown with math
Options to verify officially: Income-driven plans checked on official loan site
Payoff order choice: Highest rate first for lowest total cost
```
