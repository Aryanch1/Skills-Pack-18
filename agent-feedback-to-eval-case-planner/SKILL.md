---
name: Agent Feedback To Eval Case Planner
description: "Converts user feedback and thumbs down reports into evaluation cases so fixed problems stay fixed. Trigger with /agent-feedback-to-eval-case-planner, or in plain words such as use Agent Feedback To Eval Case Planner for this. Help trigger: /agent-feedback-to-eval-case-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Feedback To Eval Case Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Converts user feedback and thumbs down reports into evaluation cases so fixed problems stay fixed.

## How to trigger this skill

**Command style**

- `/agent-feedback-to-eval-case-planner`
- `/agent-feedback-to-eval-case-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Feedback To Eval Case Planner for this"
- "Converts user feedback and thumbs down reports into evaluation cases so fixed problems stay fixed."
- "Run /agent-feedback-to-eval-case-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-feedback-to-eval-case-planner help`
- "What does /agent-feedback-to-eval-case-planner do?"
- "What does this skill do?"
- "Explain the Agent Feedback To Eval Case Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent negative feedback
2. agent task type
3. expected correct behavior

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster feedback into failure types with counts.
2. Write one eval case per cluster with expected behavior.
3. Strip personal data from every case before adding it.
4. Add cases to the regression set run before each release.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT FEEDBACK TO EVAL CASE PLANNER RESULT
Failure clusters: <...>
Eval cases written: <...>
Privacy check: <...>
Regression placement: <...>
```

## Honesty rules

- Never copy personal user data into an eval set.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Feedback: 12 reports of wrong dates, 5 of missing citations, 3 of tone. Task: research answers.

Output:

```
AGENT FEEDBACK TO EVAL CASE PLANNER RESULT
Failure clusters: Clusters: wrong dates 12, missing citations 5, tone 3.
Eval cases written: Three eval cases written, dates and citations first.
Privacy check: All cases anonymized; no names or account details kept.
Regression placement: Cases join the pre release regression set.
```
