---
name: Recruiter Screen Answer Bank Planner
description: "Builds a recruiter screen answer bank: short honest answers to the standard screening questions, ready before January calls. Trigger with /recruiter-screen-answer-bank-planner, or in plain words such as use Recruiter Screen Answer Bank Planner for this. Help trigger: /recruiter-screen-answer-bank-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Recruiter Screen Answer Bank Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Builds a recruiter screen answer bank: short honest answers to the standard screening questions, ready before January calls.

## How to trigger this skill

**Command style**

- `/recruiter-screen-answer-bank-planner`
- `/recruiter-screen-answer-bank-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Recruiter Screen Answer Bank Planner for this"
- "Builds a recruiter screen answer bank: short honest answers to the standard screening questions, ready before January calls."
- "Run /recruiter-screen-answer-bank-planner on my details"

**Help style** - hear what this skill does without running it:

- `/recruiter-screen-answer-bank-planner help`
- "What does /recruiter-screen-answer-bank-planner do?"
- "What does this skill do?"
- "Explain the Recruiter Screen Answer Bank Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target role
2. background summary
3. constraints such as location or start date

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Draft sixty second answers for tell me about yourself and why this role.
2. Prepare honest answers on availability, location, and work authorization as the user states them.
3. Write two questions to ask every recruiter.
4. Keep answers consistent with the resume.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RECRUITER SCREEN ANSWER BANK PLANNER RESULT
Core answers: <...>
Constraint answers: <...>
Questions to ask: <...>
Consistency check: <...>
```

## Honesty rules

- Never script an answer that contradicts the resume or the user stated constraints.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Role: backend engineer. Background: four years, Java and Python. Constraints: remote or hybrid, start immediately.

Output:

```
RECRUITER SCREEN ANSWER BANK PLANNER RESULT
Core answers: Sixty second summary leads with backend systems and measurable results.
Constraint answers: Availability and location answers match stated constraints exactly.
Questions to ask: Questions cover team scope and interview process timeline.
Consistency check: All answers checked against resume dates and titles.
```
