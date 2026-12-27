---
name: Coding Interview Mistake Log Planner
description: "Logs coding interview practice mistakes by type so January practice targets the errors that actually recur. Trigger with /coding-interview-mistake-log-planner, or in plain words such as use Coding Interview Mistake Log Planner for this. Help trigger: /coding-interview-mistake-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Coding Interview Mistake Log Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Logs coding interview practice mistakes by type so January practice targets the errors that actually recur.

## How to trigger this skill

**Command style**

- `/coding-interview-mistake-log-planner`
- `/coding-interview-mistake-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Coding Interview Mistake Log Planner for this"
- "Logs coding interview practice mistakes by type so January practice targets the errors that actually recur."
- "Run /coding-interview-mistake-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/coding-interview-mistake-log-planner help`
- "What does /coding-interview-mistake-log-planner do?"
- "What does this skill do?"
- "Explain the Coding Interview Mistake Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent practice sessions
2. mistakes noticed
3. target interview date

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify mistakes: reading, algorithm choice, edge cases, syntax, time.
2. Count each type across sessions to find the dominant one.
3. Assign drills aimed at the top two mistake types.
4. Retest with a timed session and compare counts.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CODING INTERVIEW MISTAKE LOG PLANNER RESULT
Mistake counts: <...>
Dominant types: <...>
Targeted drills: <...>
Retest plan: <...>
```

## Honesty rules

- Never log a mistake type you did not actually make to fill the table.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sessions: six practice problems. Mistakes: edge cases four times, time management twice, syntax once.

Output:

```
CODING INTERVIEW MISTAKE LOG PLANNER RESULT
Mistake counts: Counts: edge cases 4, time 2, syntax 1 across six sessions.
Dominant types: Dominant: edge cases, then time management.
Targeted drills: Drills: edge case checklist before coding; timed halves.
Retest plan: Retest in one week with the same counting method.
```
