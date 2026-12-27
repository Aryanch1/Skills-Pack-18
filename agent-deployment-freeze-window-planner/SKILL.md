---
name: Agent Deployment Freeze Window Planner
description: "Plans deployment freeze windows for production agents around peak periods, with emergency change rules agreed in advance. Trigger with /agent-deployment-freeze-window-planner, or in plain words such as use Agent Deployment Freeze Window Planner for this. Help trigger: /agent-deployment-freeze-window-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Deployment Freeze Window Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Plans deployment freeze windows for production agents around peak periods, with emergency change rules agreed in advance.

## How to trigger this skill

**Command style**

- `/agent-deployment-freeze-window-planner`
- `/agent-deployment-freeze-window-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Deployment Freeze Window Planner for this"
- "Plans deployment freeze windows for production agents around peak periods, with emergency change rules agreed in advance."
- "Run /agent-deployment-freeze-window-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-deployment-freeze-window-planner help`
- "What does /agent-deployment-freeze-window-planner do?"
- "What does this skill do?"
- "Explain the Agent Deployment Freeze Window Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. peak periods
2. agent release cadence
3. emergency approvers

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Mark freeze windows on the calendar with start and end times.
2. Define what counts as an emergency change during a freeze.
3. Name who can approve an emergency change and how it is logged.
4. Schedule the first post freeze release review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DEPLOYMENT FREEZE WINDOW PLANNER RESULT
Freeze windows: <...>
Emergency definition: <...>
Approvers and logging: <...>
Post freeze review: <...>
```

## Honesty rules

- Never treat a routine improvement as an emergency to bypass a freeze.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Peak: last week of December. Cadence: weekly releases. Approvers: team lead and on call engineer.

Output:

```
AGENT DEPLOYMENT FREEZE WINDOW PLANNER RESULT
Freeze windows: Freeze from December 24 to January 2, releases resume January 3.
Emergency definition: Emergency means user facing breakage or safety issue only.
Approvers and logging: Team lead plus on call approve; every change logged with reason.
Post freeze review: Review on January 3 covers freeze incidents and queued releases.
```
