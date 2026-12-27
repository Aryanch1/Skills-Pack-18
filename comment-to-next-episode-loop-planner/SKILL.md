---
name: Comment To Next Episode Loop Planner
description: "Turns real audience comments into the next episode plan, closing the loop visibly so commenters return to see their question answered. Trigger with /comment-to-next-episode-loop-planner, or in plain words such as use Comment To Next Episode Loop Planner for this. Help trigger: /comment-to-next-episode-loop-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Comment To Next Episode Loop Planner

Author: Aryanmouli Cherupalli

Theme: 2027 Creator Growth Formats

Turns real audience comments into the next episode plan, closing the loop visibly so commenters return to see their question answered.

## How to trigger this skill

**Command style**

- `/comment-to-next-episode-loop-planner`
- `/comment-to-next-episode-loop-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Comment To Next Episode Loop Planner for this"
- "Turns real audience comments into the next episode plan, closing the loop visibly so commenters return to see their question answered."
- "Run /comment-to-next-episode-loop-planner on my details"

**Help style** - hear what this skill does without running it:

- `/comment-to-next-episode-loop-planner help`
- "What does /comment-to-next-episode-loop-planner do?"
- "What does this skill do?"
- "Explain the Comment To Next Episode Loop Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. top recent comments
2. series format
3. filming time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster comments into questions, objections, and requests.
2. Pick the cluster with repeat askers, not just the loudest single comment.
3. Open the next episode by naming the question it answers.
4. End with one specific prompt that seeds the following episode.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
COMMENT TO NEXT EPISODE LOOP PLANNER RESULT
Comment clusters: <...>
Chosen question: <...>
Episode opening: <...>
Closing prompt: <...>
```

## Honesty rules

- Never invent comments or attribute a question to viewers who did not ask it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Comments: 14 ask about cost, 6 ask about tools, 3 ask about time. Format: weekly build. Filming: two hours.

Output:

```
COMMENT TO NEXT EPISODE LOOP PLANNER RESULT
Comment clusters: Cost questions lead, then tools, then time.
Chosen question: Chosen question: what the whole build actually cost.
Episode opening: Opening shows the receipt total and promises the breakdown.
Closing prompt: Closing prompt asks which cost surprised viewers most.
```
