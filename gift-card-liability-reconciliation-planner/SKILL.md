---
name: Gift Card Liability Reconciliation Planner
description: "Reconciles outstanding gift cards so unredeemed balances are known before year end close. Planning only, not tax advice. Trigger with /gift-card-liability-reconciliation-planner, or in plain words such as use Gift Card Liability Reconciliation Planner for this. Help trigger: /gift-card-liability-reconciliation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Gift Card Liability Reconciliation Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Reconciles outstanding gift cards so unredeemed balances are known before year end close. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/gift-card-liability-reconciliation-planner`
- `/gift-card-liability-reconciliation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Gift Card Liability Reconciliation Planner for this"
- "Reconciles outstanding gift cards so unredeemed balances are known before year end close. Planning only, not tax advice."
- "Run /gift-card-liability-reconciliation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/gift-card-liability-reconciliation-planner help`
- "What does /gift-card-liability-reconciliation-planner do?"
- "What does this skill do?"
- "Explain the Gift Card Liability Reconciliation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. gift cards sold
2. redemptions recorded
3. system reports available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total cards sold and redeemed from system reports.
2. Compute the outstanding balance still owed to holders.
3. Investigate mismatches between reports and payments.
4. Record the reconciled figure for the close.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
GIFT CARD LIABILITY RECONCILIATION PLANNER RESULT
Sold and redeemed totals: <...>
Outstanding balance: <...>
Mismatches found: <...>
Reconciled figure: <...>
```

## Honesty rules

- Planning only: never write off outstanding gift card balances without professional guidance.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sold: 12,000 in gift cards. Redeemed: 9,300. Reports: point of sale export.

Output:

```
GIFT CARD LIABILITY RECONCILIATION PLANNER RESULT
Sold and redeemed totals: Sold 12,000; redeemed 9,300 per point of sale export.
Outstanding balance: Outstanding balance: 2,700 owed to card holders.
Mismatches found: One 50 mismatch traced to a manual entry, documented.
Reconciled figure: Reconciled outstanding figure recorded for close.
```
