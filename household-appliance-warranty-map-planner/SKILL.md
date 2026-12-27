---
name: Household Appliance Warranty Map Planner
description: "Maps household appliance warranties and manuals so repairs start with coverage facts, not guesswork. Trigger with /household-appliance-warranty-map-planner, or in plain words such as use Household Appliance Warranty Map Planner for this. Help trigger: /household-appliance-warranty-map-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Household Appliance Warranty Map Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Maps household appliance warranties and manuals so repairs start with coverage facts, not guesswork.

## How to trigger this skill

**Command style**

- `/household-appliance-warranty-map-planner`
- `/household-appliance-warranty-map-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Household Appliance Warranty Map Planner for this"
- "Maps household appliance warranties and manuals so repairs start with coverage facts, not guesswork."
- "Run /household-appliance-warranty-map-planner on my details"

**Help style** - hear what this skill does without running it:

- `/household-appliance-warranty-map-planner help`
- "What does /household-appliance-warranty-map-planner do?"
- "What does this skill do?"
- "Explain the Household Appliance Warranty Map Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. appliances and purchase dates
2. warranty papers or emails
3. known issues

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List each appliance with purchase date and warranty end.
2. Store manual and receipt links in one index.
3. Flag warranties expiring this year for a health check.
4. Note service contacts per appliance.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOUSEHOLD APPLIANCE WARRANTY MAP PLANNER RESULT
Appliance map: <...>
Document index: <...>
Expiring warranties: <...>
Service contacts: <...>
```

## Honesty rules

- Never state warranty coverage you have not read in the document.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Appliances: washer 2023, fridge 2021, oven 2024. Papers: emails for washer and oven, fridge unknown.

Output:

```
HOUSEHOLD APPLIANCE WARRANTY MAP PLANNER RESULT
Appliance map: Map shows washer covered to 2028, oven to 2027, fridge unknown.
Document index: Manuals and receipts indexed in one folder.
Expiring warranties: Oven warranty expiring next year flagged for a check.
Service contacts: Service contacts listed; fridge coverage to verify with seller.
```
