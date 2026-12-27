---
name: Job Description Gap Study Plan Planner
description: "Turns gaps between a target job description and current skills into a January study plan with proof of learning. Trigger with /job-description-gap-study-plan-planner, or in plain words such as use Job Description Gap Study Plan Planner for this. Help trigger: /job-description-gap-study-plan-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Job Description Gap Study Plan Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Interview Preparation

Turns gaps between a target job description and current skills into a January study plan with proof of learning.

## How to trigger this skill

**Command style**

- `/job-description-gap-study-plan-planner`
- `/job-description-gap-study-plan-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Job Description Gap Study Plan Planner for this"
- "Turns gaps between a target job description and current skills into a January study plan with proof of learning."
- "Run /job-description-gap-study-plan-planner on my details"

**Help style** - hear what this skill does without running it:

- `/job-description-gap-study-plan-planner help`
- "What does /job-description-gap-study-plan-planner do?"
- "What does this skill do?"
- "Explain the Job Description Gap Study Plan Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. target job description
2. current skills
3. hours available weekly

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split requirements into have, partial, and missing.
2. Rank missing items by how often they appear across target postings.
3. Assign study blocks with a small build or exercise as proof.
4. Set a review date to update the resume only with proven skills.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
JOB DESCRIPTION GAP STUDY PLAN PLANNER RESULT
Gap split: <...>
Priority ranking: <...>
Study blocks with proof: <...>
Resume update rule: <...>
```

## Honesty rules

- Never add a skill to the resume before the proof exercise is done.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Job wants Kubernetes, GraphQL, PostgreSQL. Current: PostgreSQL strong, GraphQL basic, no Kubernetes. Hours: six weekly.

Output:

```
JOB DESCRIPTION GAP STUDY PLAN PLANNER RESULT
Gap split: Have: PostgreSQL. Partial: GraphQL. Missing: Kubernetes.
Priority ranking: Kubernetes first, it appears in most target postings.
Study blocks with proof: Three weeks: deploy a sample app on Kubernetes as proof.
Resume update rule: Resume updated only after the deployment works.
```
