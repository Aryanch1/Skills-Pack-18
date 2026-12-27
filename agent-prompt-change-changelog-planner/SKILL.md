---
name: Agent Prompt Change Changelog Planner
description: "Keeps a changelog for production prompt changes with reason, expected effect, and rollback note per change. Trigger with /agent-prompt-change-changelog-planner, or in plain words such as use Agent Prompt Change Changelog Planner for this. Help trigger: /agent-prompt-change-changelog-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Prompt Change Changelog Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Keeps a changelog for production prompt changes with reason, expected effect, and rollback note per change.

## How to trigger this skill

**Command style**

- `/agent-prompt-change-changelog-planner`
- `/agent-prompt-change-changelog-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Prompt Change Changelog Planner for this"
- "Keeps a changelog for production prompt changes with reason, expected effect, and rollback note per change."
- "Run /agent-prompt-change-changelog-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-prompt-change-changelog-planner help`
- "What does /agent-prompt-change-changelog-planner do?"
- "What does this skill do?"
- "Explain the Agent Prompt Change Changelog Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. prompt change made
2. reason for change
3. metrics watched

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record the exact change and who approved it.
2. State the expected effect before results arrive.
3. Watch the named metrics for a set window.
4. Write the rollback step while the old version is still known.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PROMPT CHANGE CHANGELOG PLANNER RESULT
Change record: <...>
Expected effect: <...>
Watch window: <...>
Rollback step: <...>
```

## Honesty rules

- Never edit a production prompt without a dated changelog entry.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Change: added citation instruction. Reason: missing sources. Metrics: citation rate, answer length.

Output:

```
AGENT PROMPT CHANGE CHANGELOG PLANNER RESULT
Change record: Entry dated, approver named, old and new wording kept.
Expected effect: Expected: citation rate up, length slightly up.
Watch window: Watch two weeks of citation rate and length.
Rollback step: Rollback restores previous prompt version in one step.
```
