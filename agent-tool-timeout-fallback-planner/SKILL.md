---
name: Agent Tool Timeout Fallback Planner
description: "Sets timeout and fallback behavior per agent tool so one slow tool cannot stall the whole task. Trigger with /agent-tool-timeout-fallback-planner, or in plain words such as use Agent Tool Timeout Fallback Planner for this. Help trigger: /agent-tool-timeout-fallback-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Tool Timeout Fallback Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents in Production Operations

Sets timeout and fallback behavior per agent tool so one slow tool cannot stall the whole task.

## How to trigger this skill

**Command style**

- `/agent-tool-timeout-fallback-planner`
- `/agent-tool-timeout-fallback-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Tool Timeout Fallback Planner for this"
- "Sets timeout and fallback behavior per agent tool so one slow tool cannot stall the whole task."
- "Run /agent-tool-timeout-fallback-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-tool-timeout-fallback-planner help`
- "What does /agent-tool-timeout-fallback-planner do?"
- "What does this skill do?"
- "Explain the Agent Tool Timeout Fallback Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools the agent calls
2. typical response times
3. acceptable total wait

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set a timeout per tool based on its normal response time.
2. Choose the fallback: retry once, use cached data, or skip with disclosure.
3. Cap total task wait across all tools.
4. Log timeouts so chronic slow tools get fixed or replaced.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TOOL TIMEOUT FALLBACK PLANNER RESULT
Tool timeouts: <...>
Fallback per tool: <...>
Total wait cap: <...>
Timeout logging: <...>
```

## Honesty rules

- Never retry a timed out write operation blindly; check whether it landed first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tools: search two seconds, database one second, email send three seconds. Total wait acceptable: 15 seconds.

Output:

```
AGENT TOOL TIMEOUT FALLBACK PLANNER RESULT
Tool timeouts: Timeouts: search 6 seconds, database 4, email 8.
Fallback per tool: Search falls back to cache; database skips with disclosure; email checks sent status before any retry.
Total wait cap: Total cap 15 seconds, then a partial answer with explanation.
Timeout logging: Timeouts logged weekly per tool for review.
```
