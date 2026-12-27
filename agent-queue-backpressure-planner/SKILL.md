---
name: Agent Queue Backpressure Planner
description: "Designs backpressure for agent task queues so overload sheds low priority work instead of collapsing everything. Trigger with /agent-queue-backpressure-planner, or in plain words such as use Agent Queue Backpressure Planner for this. Help trigger: /agent-queue-backpressure-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Queue Backpressure Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Designs backpressure for agent task queues so overload sheds low priority work instead of collapsing everything.

## How to trigger this skill

**Command style**

- `/agent-queue-backpressure-planner`
- `/agent-queue-backpressure-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Queue Backpressure Planner for this"
- "Designs backpressure for agent task queues so overload sheds low priority work instead of collapsing everything."
- "Run /agent-queue-backpressure-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-queue-backpressure-planner help`
- "What does /agent-queue-backpressure-planner do?"
- "What does this skill do?"
- "Explain the Agent Queue Backpressure Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task types and priorities
2. peak load pattern
3. user wait expectations

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank task types by user impact when capacity runs out.
2. Set queue limits and what happens past each limit.
3. Define the message users see when work is deferred.
4. Plan catch up order after the peak passes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT QUEUE BACKPRESSURE PLANNER RESULT
Priority ranking: <...>
Queue limits: <...>
Deferral message: <...>
Catch up order: <...>
```

## Honesty rules

- Never silently drop user work; deferred work must be visible and recoverable.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: live chat answers, report generation, cleanup jobs. Peak: Monday mornings. Wait: chat under a minute.

Output:

```
AGENT QUEUE BACKPRESSURE PLANNER RESULT
Priority ranking: Ranking: live chat first, reports second, cleanup last.
Queue limits: Cleanup pauses past 100 queued tasks; reports defer past 50.
Deferral message: Message tells report users the new expected time.
Catch up order: Catch up runs oldest reports first, then cleanup.
```
