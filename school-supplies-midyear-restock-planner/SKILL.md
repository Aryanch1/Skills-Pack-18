---
name: School Supplies Midyear Restock Planner
description: "Restocks school supplies midyear from what teachers actually request and what is genuinely worn out. Trigger with /school-supplies-midyear-restock-planner, or in plain words such as use School Supplies Midyear Restock Planner for this. Help trigger: /school-supplies-midyear-restock-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# School Supplies Midyear Restock Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Restocks school supplies midyear from what teachers actually request and what is genuinely worn out.

## How to trigger this skill

**Command style**

- `/school-supplies-midyear-restock-planner`
- `/school-supplies-midyear-restock-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use School Supplies Midyear Restock Planner for this"
- "Restocks school supplies midyear from what teachers actually request and what is genuinely worn out."
- "Run /school-supplies-midyear-restock-planner on my details"

**Help style** - hear what this skill does without running it:

- `/school-supplies-midyear-restock-planner help`
- "What does /school-supplies-midyear-restock-planner do?"
- "What does this skill do?"
- "Explain the School Supplies Midyear Restock Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. teacher supply lists
2. current supplies at home
3. budget set by family

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare teacher lists with supplies already at home.
2. Buy only gaps and worn out essentials.
3. Label items that get lost often.
4. Keep a small home backup of pencils and paper.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SCHOOL SUPPLIES MIDYEAR RESTOCK PLANNER RESULT
Gap list: <...>
Purchases: <...>
Labeling plan: <...>
Home backup: <...>
```

## Honesty rules

- Never buy the full list again when half of it is already at home.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Teacher list: pencils, folders, glue, headphones. Home: pencils and folders plenty, glue dried out, headphones broken.

Output:

```
SCHOOL SUPPLIES MIDYEAR RESTOCK PLANNER RESULT
Gap list: Gaps: glue and headphones only.
Purchases: Purchases limited to those two within family budget.
Labeling plan: Headphones and folders labeled with name.
Home backup: Home backup: one pack of pencils and paper kept.
```
