---
name: Agent Eval Dataset Refresh Planner
description: "Refreshes an agent evaluation dataset with fresh real cases so scores keep reflecting current user requests. Trigger with /agent-eval-dataset-refresh-planner, or in plain words such as use Agent Eval Dataset Refresh Planner for this. Help trigger: /agent-eval-dataset-refresh-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Eval Dataset Refresh Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Refreshes an agent evaluation dataset with fresh real cases so scores keep reflecting current user requests.

## How to trigger this skill

**Command style**

- `/agent-eval-dataset-refresh-planner`
- `/agent-eval-dataset-refresh-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Eval Dataset Refresh Planner for this"
- "Refreshes an agent evaluation dataset with fresh real cases so scores keep reflecting current user requests."
- "Run /agent-eval-dataset-refresh-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-eval-dataset-refresh-planner help`
- "What does /agent-eval-dataset-refresh-planner do?"
- "What does this skill do?"
- "Explain the Agent Eval Dataset Refresh Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current eval set age and size
2. recent real request themes
3. known weak spots

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Retire cases that no longer match real usage.
2. Add recent cases covering new themes and weak spots.
3. Keep a frozen holdout slice so scores stay comparable.
4. Version the dataset and note what changed and why.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT EVAL DATASET REFRESH PLANNER RESULT
Retired cases: <...>
New cases: <...>
Holdout slice: <...>
Version note: <...>
```

## Honesty rules

- Never tune the agent on the holdout slice and then report its score as honest.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Eval set: 200 cases, six months old. New themes: billing questions. Weak spot: refunds.

Output:

```
AGENT EVAL DATASET REFRESH PLANNER RESULT
Retired cases: Retired 30 cases about a discontinued feature.
New cases: Added 40 billing and refund cases from recent themes, anonymized.
Holdout slice: Holdout: 50 original cases frozen for comparison.
Version note: Dataset version 7 note lists additions, retirements, and reasons.
```
