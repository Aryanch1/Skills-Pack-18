---
name: Agent Model Upgrade Shadow Eval Planner
description: "Evaluates a new model version in shadow mode against production traffic before any user sees its answers. Trigger with /agent-model-upgrade-shadow-eval-planner, or in plain words such as use Agent Model Upgrade Shadow Eval Planner for this. Help trigger: /agent-model-upgrade-shadow-eval-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Model Upgrade Shadow Eval Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Evaluates a new model version in shadow mode against production traffic before any user sees its answers.

## How to trigger this skill

**Command style**

- `/agent-model-upgrade-shadow-eval-planner`
- `/agent-model-upgrade-shadow-eval-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Model Upgrade Shadow Eval Planner for this"
- "Evaluates a new model version in shadow mode against production traffic before any user sees its answers."
- "Run /agent-model-upgrade-shadow-eval-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-model-upgrade-shadow-eval-planner help`
- "What does /agent-model-upgrade-shadow-eval-planner do?"
- "What does this skill do?"
- "Explain the Agent Model Upgrade Shadow Eval Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current and candidate model
2. traffic sample plan
3. quality and cost measures

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Mirror a sample of real requests to the candidate without showing results.
2. Score both models on the same cases, blind where possible.
3. Compare cost and latency beside quality.
4. Set the promotion rule before seeing results.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MODEL UPGRADE SHADOW EVAL PLANNER RESULT
Shadow setup: <...>
Scoring method: <...>
Cost and latency view: <...>
Promotion rule: <...>
```

## Honesty rules

- Never promote a model on vendor claims without shadow results on your own traffic.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Current model A, candidate B. Sample: 10 percent of requests for a week. Measures: accuracy, cost, latency.

Output:

```
AGENT MODEL UPGRADE SHADOW EVAL PLANNER RESULT
Shadow setup: Shadow runs 10 percent of requests for seven days, answers hidden.
Scoring method: Blind scoring on accuracy for the same cases.
Cost and latency view: Cost and latency compared per thousand requests.
Promotion rule: Promote only if accuracy is not worse and cost rise is under the agreed cap.
```
