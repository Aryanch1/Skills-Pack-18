---
name: Fixed Asset Register Update Planner
description: "Updates the fixed asset register: equipment bought, sold, or retired this year, with dates and costs from records. Planning only, not tax advice. Trigger with /fixed-asset-register-update-planner, or in plain words such as use Fixed Asset Register Update Planner for this. Help trigger: /fixed-asset-register-update-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Fixed Asset Register Update Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Updates the fixed asset register: equipment bought, sold, or retired this year, with dates and costs from records. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/fixed-asset-register-update-planner`
- `/fixed-asset-register-update-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Fixed Asset Register Update Planner for this"
- "Updates the fixed asset register: equipment bought, sold, or retired this year, with dates and costs from records. Planning only, not tax advice."
- "Run /fixed-asset-register-update-planner on my details"

**Help style** - hear what this skill does without running it:

- `/fixed-asset-register-update-planner help`
- "What does /fixed-asset-register-update-planner do?"
- "What does this skill do?"
- "Explain the Fixed Asset Register Update Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. equipment purchases
2. disposals or retirements
3. existing register

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Add new assets with purchase date, cost, and location.
2. Mark disposals with date and proceeds as recorded.
3. Spot check that listed assets still exist.
4. Hand the updated register to the accountant.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FIXED ASSET REGISTER UPDATE PLANNER RESULT
Assets added: <...>
Disposals recorded: <...>
Existence check: <...>
Register handoff: <...>
```

## Honesty rules

- Planning only: never choose depreciation treatment; record facts for the accountant.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Purchases: laptop 1,800 in March, camera 2,400 in August. Retired: old printer. Register: spreadsheet from last year.

Output:

```
FIXED ASSET REGISTER UPDATE PLANNER RESULT
Assets added: Laptop and camera added with dates, costs, and locations.
Disposals recorded: Printer marked retired with disposal date.
Existence check: Spot check confirmed both new assets on site.
Register handoff: Updated register sent to the accountant.
```
