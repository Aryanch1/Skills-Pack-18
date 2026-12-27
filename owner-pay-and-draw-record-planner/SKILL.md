---
name: Owner Pay And Draw Record Planner
description: "Organizes owner pay and draw records for the year so personal and business money stay clearly separated. Planning only, not tax advice. Trigger with /owner-pay-and-draw-record-planner, or in plain words such as use Owner Pay And Draw Record Planner for this. Help trigger: /owner-pay-and-draw-record-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Owner Pay And Draw Record Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Organizes owner pay and draw records for the year so personal and business money stay clearly separated. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/owner-pay-and-draw-record-planner`
- `/owner-pay-and-draw-record-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Owner Pay And Draw Record Planner for this"
- "Organizes owner pay and draw records for the year so personal and business money stay clearly separated. Planning only, not tax advice."
- "Run /owner-pay-and-draw-record-planner on my details"

**Help style** - hear what this skill does without running it:

- `/owner-pay-and-draw-record-planner help`
- "What does /owner-pay-and-draw-record-planner do?"
- "What does this skill do?"
- "Explain the Owner Pay And Draw Record Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. owner payments made
2. how they were recorded
3. business structure as stated by owner

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every owner payment with date and amount from records.
2. Separate salary style payments from draws as recorded.
3. Flag payments with no record or unclear purpose.
4. Prepare the summary the accountant asked for.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OWNER PAY AND DRAW RECORD PLANNER RESULT
Payment list: <...>
Salary versus draws: <...>
Unclear items: <...>
Accountant summary: <...>
```

## Honesty rules

- Planning only: never decide how owner pay should be taxed; that is the accountant call.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Payments: monthly draws plus two larger transfers. Records: bank memos only. Structure: single member LLC as stated.

Output:

```
OWNER PAY AND DRAW RECORD PLANNER RESULT
Payment list: Twelve monthly draws and two larger transfers listed with dates.
Salary versus draws: All recorded as draws; none recorded as salary.
Unclear items: Two transfers lack memos and are flagged for owner notes.
Accountant summary: Summary prepared for the accountant with flags visible.
```
