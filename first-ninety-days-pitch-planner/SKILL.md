---
name: First Ninety Days Pitch Planner
description: "Builds a first ninety days pitch for final interviews: learn, deliver, and improve phases grounded in the role description. Trigger with /first-ninety-days-pitch-planner, or in plain words such as use First Ninety Days Pitch Planner for this. Help trigger: /first-ninety-days-pitch-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# First Ninety Days Pitch Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Builds a first ninety days pitch for final interviews: learn, deliver, and improve phases grounded in the role description.

## How to trigger this skill

**Command style**

- `/first-ninety-days-pitch-planner`
- `/first-ninety-days-pitch-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use First Ninety Days Pitch Planner for this"
- "Builds a first ninety days pitch for final interviews: learn, deliver, and improve phases grounded in the role description."
- "Run /first-ninety-days-pitch-planner on my details"

**Help style** - hear what this skill does without running it:

- `/first-ninety-days-pitch-planner help`
- "What does /first-ninety-days-pitch-planner do?"
- "What does this skill do?"
- "Explain the First Ninety Days Pitch Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. role description
2. team context known
3. user strengths

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Phase one: learn systems, people, and current pain points.
2. Phase two: ship one visible improvement with the team.
3. Phase three: propose a measured improvement with evidence.
4. Name risks and how the plan adapts if priorities differ.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FIRST NINETY DAYS PITCH PLANNER RESULT
Days 1 to 30: <...>
Days 31 to 60: <...>
Days 61 to 90: <...>
Risks and adaptation: <...>
```

## Honesty rules

- Never promise deliverables that depend on access or data you have not seen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Role: backend engineer, payments team. Context: migration underway. Strengths: APIs and testing.

Output:

```
FIRST NINETY DAYS PITCH PLANNER RESULT
Days 1 to 30: Learn: payment flows, on call patterns, migration status.
Days 31 to 60: Deliver: own one API endpoint migration with tests.
Days 61 to 90: Improve: propose latency or reliability work backed by metrics.
Risks and adaptation: Risk: migration priorities shift; plan rechecks at day 30.
```
