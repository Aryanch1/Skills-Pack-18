---
name: Business Mileage Log Rebuild Planner
description: "Rebuilds a business mileage log from calendars and receipts when the original log has gaps. Planning only, not tax advice. Trigger with /business-mileage-log-rebuild-planner, or in plain words such as use Business Mileage Log Rebuild Planner for this. Help trigger: /business-mileage-log-rebuild-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Business Mileage Log Rebuild Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Rebuilds a business mileage log from calendars and receipts when the original log has gaps. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/business-mileage-log-rebuild-planner`
- `/business-mileage-log-rebuild-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Business Mileage Log Rebuild Planner for this"
- "Rebuilds a business mileage log from calendars and receipts when the original log has gaps. Planning only, not tax advice."
- "Run /business-mileage-log-rebuild-planner on my details"

**Help style** - hear what this skill does without running it:

- `/business-mileage-log-rebuild-planner help`
- "What does /business-mileage-log-rebuild-planner do?"
- "What does this skill do?"
- "Explain the Business Mileage Log Rebuild Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. calendar trips
2. fuel or toll receipts
3. vehicle used

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Match calendar trips to dates, destinations, and purpose.
2. Cross check receipts against trip dates.
3. Mark trips that cannot be evidenced instead of inventing them.
4. Total evidenced business miles for the accountant.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BUSINESS MILEAGE LOG REBUILD PLANNER RESULT
Matched trips: <...>
Receipt cross check: <...>
Unevidenced trips: <...>
Evidenced total: <...>
```

## Honesty rules

- Planning only: never invent trips or miles; unevidenced travel stays flagged.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Calendar shows 40 client trips. Receipts cover 32 of them. One vehicle used for business and personal.

Output:

```
BUSINESS MILEAGE LOG REBUILD PLANNER RESULT
Matched trips: Forty trips matched to client visits with purposes.
Receipt cross check: Thirty two trips supported by toll or fuel receipts.
Unevidenced trips: Eight trips flagged unevidenced, not estimated.
Evidenced total: Evidenced total handed to the accountant with flags.
```
