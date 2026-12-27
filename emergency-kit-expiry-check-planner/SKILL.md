---
name: Emergency Kit Expiry Check Planner
description: "Checks the home emergency kit for expired food, medicine, and dead batteries, with a restock list. Trigger with /emergency-kit-expiry-check-planner, or in plain words such as use Emergency Kit Expiry Check Planner for this. Help trigger: /emergency-kit-expiry-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Emergency Kit Expiry Check Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Checks the home emergency kit for expired food, medicine, and dead batteries, with a restock list.

## How to trigger this skill

**Command style**

- `/emergency-kit-expiry-check-planner`
- `/emergency-kit-expiry-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Emergency Kit Expiry Check Planner for this"
- "Checks the home emergency kit for expired food, medicine, and dead batteries, with a restock list."
- "Run /emergency-kit-expiry-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/emergency-kit-expiry-check-planner help`
- "What does /emergency-kit-expiry-check-planner do?"
- "What does this skill do?"
- "Explain the Emergency Kit Expiry Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. kit contents
2. household members and needs
3. last checked date

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List contents with expiry dates where printed.
2. Flag expired or soon expiring items for replacement.
3. Check batteries, flashlight, and radio function.
4. Set the next check date six months out.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EMERGENCY KIT EXPIRY CHECK PLANNER RESULT
Contents with dates: <...>
Replacement flags: <...>
Function checks: <...>
Next check date: <...>
```

## Honesty rules

- Never keep expired medicine in the kit as a backup; replace it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Kit: water, bars, first aid, flashlight, batteries, one expired medicine. Last checked: a year ago.

Output:

```
EMERGENCY KIT EXPIRY CHECK PLANNER RESULT
Contents with dates: Contents listed; medicine expired, bars expire in two months.
Replacement flags: Replace medicine now, bars this month.
Function checks: Flashlight works; spare batteries dead and replaced.
Next check date: Next check set for July with a calendar reminder.
```
