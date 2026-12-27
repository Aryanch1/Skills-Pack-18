---
name: Agent Oncall Handoff Brief Planner
description: "Builds the on call handoff brief for agent operations: open incidents, risky changes, and watch items in one page. Trigger with /agent-oncall-handoff-brief-planner, or in plain words such as use Agent Oncall Handoff Brief Planner for this. Help trigger: /agent-oncall-handoff-brief-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Oncall Handoff Brief Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Builds the on call handoff brief for agent operations: open incidents, risky changes, and watch items in one page.

## How to trigger this skill

**Command style**

- `/agent-oncall-handoff-brief-planner`
- `/agent-oncall-handoff-brief-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Oncall Handoff Brief Planner for this"
- "Builds the on call handoff brief for agent operations: open incidents, risky changes, and watch items in one page."
- "Run /agent-oncall-handoff-brief-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-oncall-handoff-brief-planner help`
- "What does /agent-oncall-handoff-brief-planner do?"
- "What does this skill do?"
- "Explain the Agent Oncall Handoff Brief Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. open incidents
2. recent changes
3. upcoming risky events

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with anything that can page the next person.
2. Summarize recent changes and their watch metrics.
3. List scheduled events that raise risk, with times.
4. End with exact first actions if the known issue recurs.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT ONCALL HANDOFF BRIEF PLANNER RESULT
Page risks: <...>
Recent changes: <...>
Risky events: <...>
First actions: <...>
```

## Honesty rules

- Never hand off a known recurring issue without written first actions.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Incidents: intermittent search timeouts. Changes: new model version yesterday. Events: marketing launch Friday.

Output:

```
AGENT ONCALL HANDOFF BRIEF PLANNER RESULT
Page risks: Page risk: search timeouts roughly hourly at peak.
Recent changes: Change: model version updated; watch answer quality reports.
Risky events: Risky event: Friday launch may triple traffic.
First actions: First action: check search provider status, then enable cached mode.
```
