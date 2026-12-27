---
name: Loan Covenant Document Prep Planner
description: "Prepares the document packet a lender requires for covenant checks, from the loan agreement terms the owner supplies. Planning only, not financial advice. Trigger with /loan-covenant-document-prep-planner, or in plain words such as use Loan Covenant Document Prep Planner for this. Help trigger: /loan-covenant-document-prep-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Loan Covenant Document Prep Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Prepares the document packet a lender requires for covenant checks, from the loan agreement terms the owner supplies. Planning only, not financial advice.

## How to trigger this skill

**Command style**

- `/loan-covenant-document-prep-planner`
- `/loan-covenant-document-prep-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Loan Covenant Document Prep Planner for this"
- "Prepares the document packet a lender requires for covenant checks, from the loan agreement terms the owner supplies. Planning only, not financial advice."
- "Run /loan-covenant-document-prep-planner on my details"

**Help style** - hear what this skill does without running it:

- `/loan-covenant-document-prep-planner help`
- "What does /loan-covenant-document-prep-planner do?"
- "What does this skill do?"
- "Explain the Loan Covenant Document Prep Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. loan agreement requirements
2. financial reports available
3. submission deadline

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract each required document and ratio from the agreement.
2. Match each requirement to the report that proves it.
3. Flag figures that look close to a covenant limit for the owner.
4. Assemble the packet with a cover index.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOAN COVENANT DOCUMENT PREP PLANNER RESULT
Requirements list: <...>
Evidence matched: <...>
Close call flags: <...>
Packet index: <...>
```

## Honesty rules

- Planning only: never certify covenant compliance; prepare documents for the lender and accountant.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Requirements: annual statements and a debt ratio. Reports: year end profit and loss, balance sheet. Deadline: March 31.

Output:

```
LOAN COVENANT DOCUMENT PREP PLANNER RESULT
Requirements list: Requirements: statements plus debt ratio calculation.
Evidence matched: Matched to profit and loss and balance sheet.
Close call flags: Debt ratio flagged as close to the limit for owner review.
Packet index: Packet indexed and ready before March 31.
```
