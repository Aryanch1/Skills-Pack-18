---
name: Creator Search Intent Title Bank Planner
description: "Builds a bank of search intent titles from phrases viewers actually type, mapped to videos the creator can honestly deliver. Trigger with /creator-search-intent-title-bank-planner, or in plain words such as use Creator Search Intent Title Bank Planner for this. Help trigger: /creator-search-intent-title-bank-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Search Intent Title Bank Planner

Author: Aryanmouli Cherupalli

Theme: 2027 Creator Growth Formats

Builds a bank of search intent titles from phrases viewers actually type, mapped to videos the creator can honestly deliver.

## How to trigger this skill

**Command style**

- `/creator-search-intent-title-bank-planner`
- `/creator-search-intent-title-bank-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Search Intent Title Bank Planner for this"
- "Builds a bank of search intent titles from phrases viewers actually type, mapped to videos the creator can honestly deliver."
- "Run /creator-search-intent-title-bank-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-search-intent-title-bank-planner help`
- "What does /creator-search-intent-title-bank-planner do?"
- "What does this skill do?"
- "Explain the Creator Search Intent Title Bank Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. channel topic
2. viewer search phrases or comments
3. videos already published

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group phrases by intent: how to, comparison, mistake, and cost.
2. Drop phrases the channel cannot answer from real experience.
3. Write one clear title per kept phrase without clickbait gaps.
4. Order the bank by demand signals the user supplied.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR SEARCH INTENT TITLE BANK PLANNER RESULT
Intent groups: <...>
Dropped phrases: <...>
Title bank: <...>
Posting order: <...>
```

## Honesty rules

- Never promise an answer in a title that the video does not deliver.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Topic: home coffee. Phrases: why espresso tastes sour, cheap grinder worth it, best beans. Published: bean guide.

Output:

```
CREATOR SEARCH INTENT TITLE BANK PLANNER RESULT
Intent groups: How to: sour espresso. Comparison: cheap grinder. Cost: beans already covered.
Dropped phrases: Dropped: best beans, already published and still current.
Title bank: Titles: Why Your Espresso Tastes Sour; Is a Cheap Grinder Worth It.
Posting order: Order: sour espresso first, grinder second.
```
