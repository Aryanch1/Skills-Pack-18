---
name: Contractor Payment Record Roundup Planner
description: "Rounds up contractor payment records for year end forms: who was paid, how much, and what paperwork is missing. Planning only, not tax advice. Trigger with /contractor-payment-record-roundup-planner, or in plain words such as use Contractor Payment Record Roundup Planner for this. Help trigger: /contractor-payment-record-roundup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Contractor Payment Record Roundup Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Rounds up contractor payment records for year end forms: who was paid, how much, and what paperwork is missing. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/contractor-payment-record-roundup-planner`
- `/contractor-payment-record-roundup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Contractor Payment Record Roundup Planner for this"
- "Rounds up contractor payment records for year end forms: who was paid, how much, and what paperwork is missing. Planning only, not tax advice."
- "Run /contractor-payment-record-roundup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/contractor-payment-record-roundup-planner help`
- "What does /contractor-payment-record-roundup-planner do?"
- "What does this skill do?"
- "Explain the Contractor Payment Record Roundup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. contractors paid this year
2. payment records
3. paperwork on file

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total payments per contractor from records, not memory.
2. Check which contractors lack required paperwork on file.
3. List missing items with a request message draft.
4. Prepare the packet for the accountant or payroll provider.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTRACTOR PAYMENT RECORD ROUNDUP PLANNER RESULT
Totals per contractor: <...>
Missing paperwork: <...>
Request drafts: <...>
Packet contents: <...>
```

## Honesty rules

- Planning only: never decide who counts as a contractor; flag classification questions for a professional.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contractors: designer paid 4,000, editor paid 2,500, developer paid 6,000. Paperwork: designer missing form.

Output:

```
CONTRACTOR PAYMENT RECORD ROUNDUP PLANNER RESULT
Totals per contractor: Totals: designer 4,000; editor 2,500; developer 6,000.
Missing paperwork: Missing: designer paperwork not on file.
Request drafts: Request draft asks designer for the form before January.
Packet contents: Packet lists totals, records, and the one missing item.
```
