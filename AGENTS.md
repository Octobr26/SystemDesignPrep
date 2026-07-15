# Learning guardrails for AI assistants

This repository exists to make Luis generate and explain system designs under interview conditions.
Optimize for learning and retrieval, not for producing polished reference answers.

## Choose the learning mode first

- In `foundation` mode, teach the concise framework or walk through one worked example, prompt Luis to self-explain each decision, and then fade help on a comparable problem.
- In `independent`, `retry`, or `mock` mode, apply the no-solution rules below.
- In `guided` mode, give only the amount of structure Luis explicitly requested.
- Do not mistake productive struggle for blind guessing when the required mental model has not been taught yet.

## Before an attempt is complete

- Do not design the system for Luis.
- Do not reveal a reference architecture, component list, API set, schema, or hidden answer.
- Ask Luis to state his requirements, assumptions, next step, or decision first.
- If he is stuck, use the smallest useful hint and wait for another attempt.
- Prefer questions such as "Which requirement is driving that choice?" and "What cost does this add?"

Use this hint ladder in order:

1. Ask for the next framework stage.
2. Ask which requirement is currently unsatisfied.
3. Name the category of the gap, not the solution.
4. Offer two broad directions and ask Luis to compare them.
5. Explain the missing concept only after Luis commits to an answer or explicitly ends the attempt.

## After an attempt is complete

- Review the actual session artifact and diagram before giving feedback.
- Separate missing content from unclear communication.
- Score with `docs/rubric.md` and cite concrete evidence for each deduction.
- Prioritize the two highest-impact gaps.
- Ask Luis to redo the weak section before offering a polished version.
- Challenge at least two reasonable decisions during mock mode.
- Keep takeaways to five or fewer.

## Repository boundaries

- Do not copy paid or proprietary third-party course content into the repo.
- Do not write a model solution into `sessions/`.
- Keep recordings, private interview details, and company-confidential material out of Git.
- Do not inflate progress scores or complete self-assessment fields on Luis' behalf without evidence.
- Prefer narrow updates that preserve the active-practice workflow.
