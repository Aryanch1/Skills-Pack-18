---
name: Sales Tax Filing Calendar Prep Planner
description: "Builds a sales tax filing calendar with due dates and data needed per filing, from rules the owner supplies. Planning only, not tax advice. Trigger with /sales-tax-filing-calendar-prep-planner, or in plain words such as use Sales Tax Filing Calendar Prep Planner for this. Help trigger: /sales-tax-filing-calendar-prep-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Sales Tax Filing Calendar Prep Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Builds a sales tax filing calendar with due dates and data needed per filing, from rules the owner supplies. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/sales-tax-filing-calendar-prep-planner`
- `/sales-tax-filing-calendar-prep-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sales Tax Filing Calendar Prep Planner for this"
- "Builds a sales tax filing calendar with due dates and data needed per filing, from rules the owner supplies. Planning only, not tax advice."
- "Run /sales-tax-filing-calendar-prep-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sales-tax-filing-calendar-prep-planner help`
- "What does /sales-tax-filing-calendar-prep-planner do?"
- "What does this skill do?"
- "Explain the Sales Tax Filing Calendar Prep Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. states or regions where sales occur
2. filing frequency as stated
3. sales reports available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each filing to its due date on a twelve month calendar.
2. List the sales data each filing needs and where it comes from.
3. Set preparation reminders ahead of each due date.
4. Flag any region where the owner is unsure of obligations for professional advice.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SALES TAX FILING CALENDAR PREP PLANNER RESULT
Filing calendar: <...>
Data per filing: <...>
Preparation reminders: <...>
Questions for a professional: <...>
```

## Honesty rules

- Planning only: never state a tax obligation or rate as fact; verify with a professional.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sales in two states. Frequency: quarterly in one, monthly in the other, as stated. Reports: store platform exports.

Output:

```
SALES TAX FILING CALENDAR PREP PLANNER RESULT
Filing calendar: Calendar shows four quarterly and twelve monthly due dates.
Data per filing: Each filing pulls the platform sales export for its period.
Preparation reminders: Reminders set seven days before every due date.
Questions for a professional: Unsure region flagged for the accountant, not guessed.
```
