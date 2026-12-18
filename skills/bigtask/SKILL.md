---
name: bigtask
description: Use before starting any multi-part or multi-hour task (redesigns, multi-phase builds, document rewrites, anything with 3+ distinct deliverables). Structures a vague multi-part ask into Role/Objective/Context/Constraints/Success-Criteria before any work begins, so Claude doesn't have to parse a run-on paragraph and guess scope.
user-invocable: true
---

# /bigtask — Structured Task Brief

Arguments passed: $ARGUMENTS

Do NOT start executing yet. First, turn the user's raw request in $ARGUMENTS
into a structured brief using this template, filling in what you can infer
and explicitly flagging what's ambiguous or missing:

## Role
(What kind of expert should I act as for this task — if unclear, ask or infer from context)

## Objective
(One or two sentences: what does "done" look like)

## Context & files to analyze
(What existing files/repos/docs need to be read before writing anything —
list them explicitly, don't assume)

## Deliverables
(Numbered list — every distinct output the user wants, split out from the
run-on request. This is usually where the real scope becomes visible.)

## Constraints
(Tone, format, things explicitly NOT to touch, style to match, etc.)

## Success criteria
(How will the user know each deliverable is actually correct/acceptable —
ask them directly if it's not obvious from the request)

Present this brief back to the user for a quick confirm/correct BEFORE
doing any file reads or edits beyond what's needed to fill in the template.

Once confirmed, use the brief to write a step-by-step plan, in plan mode if
it is available. Start the work only after the user approves the plan.
