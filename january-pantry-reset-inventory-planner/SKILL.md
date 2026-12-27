---
name: January Pantry Reset Inventory Planner
description: "Resets the pantry in January: inventory what exists, plan meals around it, and stop duplicate buying. Trigger with /january-pantry-reset-inventory-planner, or in plain words such as use January Pantry Reset Inventory Planner for this. Help trigger: /january-pantry-reset-inventory-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# January Pantry Reset Inventory Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Resets the pantry in January: inventory what exists, plan meals around it, and stop duplicate buying.

## How to trigger this skill

**Command style**

- `/january-pantry-reset-inventory-planner`
- `/january-pantry-reset-inventory-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use January Pantry Reset Inventory Planner for this"
- "Resets the pantry in January: inventory what exists, plan meals around it, and stop duplicate buying."
- "Run /january-pantry-reset-inventory-planner on my details"

**Help style** - hear what this skill does without running it:

- `/january-pantry-reset-inventory-planner help`
- "What does /january-pantry-reset-inventory-planner do?"
- "What does this skill do?"
- "Explain the January Pantry Reset Inventory Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. pantry contents list
2. household size
3. dietary needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group contents by expiry urgency and category.
2. Build a use first list for items expiring soonest.
3. Plan a week of meals anchored on use first items.
4. Write the restock list only for true gaps.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JANUARY PANTRY RESET INVENTORY PLANNER RESULT
Pantry groups: <...>
Use first list: <...>
Meal anchors: <...>
Restock gaps: <...>
```

## Honesty rules

- Never plan meals around expired food; discard and note it instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contents: rice, lentils, canned tomatoes, pasta, spices, two expired sauces. Household: three people.

Output:

```
JANUARY PANTRY RESET INVENTORY PLANNER RESULT
Pantry groups: Groups: grains, pulses, canned goods, spices; expired sauces discarded.
Use first list: Use first: lentils and canned tomatoes nearing expiry.
Meal anchors: Meals anchored on lentil soup and tomato pasta this week.
Restock gaps: Restock only cooking oil and onions, the true gaps.
```
