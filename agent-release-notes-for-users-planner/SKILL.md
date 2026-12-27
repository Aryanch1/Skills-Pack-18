---
name: Agent Release Notes For Users Planner
description: "Turns agent changes into plain user facing release notes: what changed, who it affects, and what to try. Trigger with /agent-release-notes-for-users-planner, or in plain words such as use Agent Release Notes For Users Planner for this. Help trigger: /agent-release-notes-for-users-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Release Notes For Users Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Turns agent changes into plain user facing release notes: what changed, who it affects, and what to try.

## How to trigger this skill

**Command style**

- `/agent-release-notes-for-users-planner`
- `/agent-release-notes-for-users-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Release Notes For Users Planner for this"
- "Turns agent changes into plain user facing release notes: what changed, who it affects, and what to try."
- "Run /agent-release-notes-for-users-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-release-notes-for-users-planner help`
- "What does /agent-release-notes-for-users-planner do?"
- "What does this skill do?"
- "Explain the Agent Release Notes For Users Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. changes shipped
2. affected user groups
3. known limitations

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group changes by user benefit, not internal component.
2. State behavior changes users will notice, including removals.
3. Give one concrete thing to try per headline change.
4. List known limitations honestly at the end.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RELEASE NOTES FOR USERS PLANNER RESULT
Headline changes: <...>
Behavior changes: <...>
Try this prompts: <...>
Known limitations: <...>
```

## Honesty rules

- Never announce a capability that is not live for the readers addressed.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Changes: faster answers, new summary format, removed beta export. Users: all subscribers. Limit: summaries cap at ten pages.

Output:

```
AGENT RELEASE NOTES FOR USERS PLANNER RESULT
Headline changes: Headline: answers faster and summaries easier to scan.
Behavior changes: Behavior change: beta export removed; summaries now structured.
Try this prompts: Try this: ask for a summary of a long document.
Known limitations: Limitation stated: summaries cover the first ten pages.
```
