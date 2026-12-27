---
name: Family Calendar Conflict Reset Planner
description: "Resets the family calendar for 2027 by surfacing recurring conflicts and assigning owners before January fills up. Trigger with /family-calendar-conflict-reset-planner, or in plain words such as use Family Calendar Conflict Reset Planner for this. Help trigger: /family-calendar-conflict-reset-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Family Calendar Conflict Reset Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Resets the family calendar for 2027 by surfacing recurring conflicts and assigning owners before January fills up.

## How to trigger this skill

**Command style**

- `/family-calendar-conflict-reset-planner`
- `/family-calendar-conflict-reset-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Family Calendar Conflict Reset Planner for this"
- "Resets the family calendar for 2027 by surfacing recurring conflicts and assigning owners before January fills up."
- "Run /family-calendar-conflict-reset-planner on my details"

**Help style** - hear what this skill does without running it:

- `/family-calendar-conflict-reset-planner help`
- "What does /family-calendar-conflict-reset-planner do?"
- "What does this skill do?"
- "Explain the Family Calendar Conflict Reset Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recurring commitments
2. school and work schedules
3. known conflict points

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Overlay all recurring commitments on one weekly view.
2. Mark collisions and near collisions with travel time.
3. Assign an owner and a backup per recurring event.
4. Set a weekly ten minute calendar check.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FAMILY CALENDAR CONFLICT RESET PLANNER RESULT
Weekly overlay: <...>
Collisions marked: <...>
Owners and backups: <...>
Weekly check: <...>
```

## Honesty rules

- Never double book a person and call it flexibility; resolve or drop.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Commitments: school run, two sports practices, late work Thursdays. Conflict: Thursday pickup.

Output:

```
FAMILY CALENDAR CONFLICT RESET PLANNER RESULT
Weekly overlay: Overlay shows Thursday pickup collides with late work.
Collisions marked: Collision marked with travel time included.
Owners and backups: Pickup owner switches to the other parent Thursdays, backup named.
Weekly check: Sunday ten minute check reviews the week ahead.
```
