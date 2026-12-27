---
name: Agent Dependency Outage Playbook Planner
description: "Writes the playbook for when a model, tool, or data dependency an agent relies on goes down. Trigger with /agent-dependency-outage-playbook-planner, or in plain words such as use Agent Dependency Outage Playbook Planner for this. Help trigger: /agent-dependency-outage-playbook-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Dependency Outage Playbook Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Writes the playbook for when a model, tool, or data dependency an agent relies on goes down.

## How to trigger this skill

**Command style**

- `/agent-dependency-outage-playbook-planner`
- `/agent-dependency-outage-playbook-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Dependency Outage Playbook Planner for this"
- "Writes the playbook for when a model, tool, or data dependency an agent relies on goes down."
- "Run /agent-dependency-outage-playbook-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-dependency-outage-playbook-planner help`
- "What does /agent-dependency-outage-playbook-planner do?"
- "What does this skill do?"
- "Explain the Agent Dependency Outage Playbook Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent dependencies
2. user facing promises
3. fallback options

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List each dependency and what breaks without it.
2. Define the degraded mode users see for each outage.
3. Write the status message and support handoff per dependency.
4. Set the recovery check before full service resumes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DEPENDENCY OUTAGE PLAYBOOK PLANNER RESULT
Dependency map: <...>
Degraded modes: <...>
Status messages: <...>
Recovery checks: <...>
```

## Honesty rules

- Never let the agent silently pretend a broken dependency still works.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dependencies: model API, search tool, orders database. Promise: answers in under a minute. Fallback: cached answers.

Output:

```
AGENT DEPENDENCY OUTAGE PLAYBOOK PLANNER RESULT
Dependency map: Model down breaks answers; search down breaks freshness; database down breaks order status.
Degraded modes: Degraded mode serves cached answers with a visible freshness note.
Status messages: Status message names the affected feature and expected update time.
Recovery checks: Recovery requires ten successful test requests before full reopen.
```
