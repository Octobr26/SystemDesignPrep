# The active learning protocol

Reading is preparation, not completion.
A study block counts only when it produces evidence that the idea can be recalled and used without the source open.

## Choose the mode from what you can do now

| Current ability | Mode | What must happen next |
| --- | --- | --- |
| I cannot explain the basic idea or recognize when it matters | `foundation` | Study one worked example, reconstruct it, then attempt a comparable case |
| I understand the vocabulary but cannot make the decisions | `guided` | Ask for one small hint at a time and record where guidance was needed |
| I can start and make decisions without notes | `independent` | Complete a timed design before opening references |
| I have attempted this problem before | `retry` | Rebuild it from a blank board with a changed requirement |
| I need realistic interview evidence | `mock` | Let another person control the prompt and challenges |

Do not use `independent` mode to test knowledge that has never been taught.
Do not stay in `foundation` mode after you can explain and apply the idea.

## Foundation loop

Use this when a framework stage or system pattern is genuinely new.

1. **Predict for 5 minutes.** Write what you think the requirement demands and where the difficult decision will be.
2. **Study one worked example for at most 25 minutes.** Before revealing each decision, pause and predict it.
3. **Close the source.** Rebuild the requirements, request path, state, and major decisions from memory.
4. **Explain the decisions.** For each one, name its requirement, benefit, cost, and revisit condition.
5. **Attempt a comparable case.** Change the domain or one important constraint so recall alone is insufficient.
6. **Check and repair.** Reopen the source only after the attempt, identify the two largest gaps, and redo the weak section.
7. **Schedule retrieval.** Create at most three decision-sized recall prompts and record the result with `scripts/log-recall`.

If the source stays open during reconstruction or transfer, the block is still study rather than retrieval.

## Independent loop

1. Run cold retrieval before seeing the full prompt.
2. Design for 45 minutes with references closed and narration on.
3. Score the artifact and recording with the rubric.
4. Select the two highest-impact gaps.
5. Open only the material needed to answer those gaps.
6. Close the material and immediately redo the weak 10-15 minutes.
7. Log the score and next retry date before stopping.

## The smallest useful hint

When stuck, use help in this order and stop as soon as movement resumes:

1. Name the next framework stage.
2. Ask which requirement is not yet satisfied.
3. Name the category of the gap.
4. Compare two broad directions.
5. Explain the missing concept only after committing to an answer.

Record the highest hint level used.
The goal is not zero help immediately; it is less help on the next comparable attempt.

## Retrieval rules

A recall prompt should force a decision rather than request a definition.

Prefer:

- Which requirement makes this technique necessary?
- What is the simplest default and when does it fail?
- What guarantee does this choice provide and what does it cost?
- What changed requirement would make you choose something else?

Avoid cards that can be answered with a detached vocabulary definition.

After a recall, log the result:

```sh
./scripts/log-recall cache-aside miss 2026-07-19-bitly-attempt-1
./scripts/log-recall cache-aside hard 2026-07-20-bitly-attempt-2
./scripts/log-recall cache-aside good 2026-07-23-yelp-attempt-1
./scripts/log-recall cache-aside easy 2026-07-30-news-feed-attempt-1
```

The script schedules another recall after 1, 3, 7, or 14 days respectively.
Those intervals are starting heuristics, not scientifically established constants.

## Definition of a completed learning block

Before stopping, there should be evidence of all four:

- **Recall:** something was reconstructed with the source closed.
- **Application:** the idea changed a concrete design decision.
- **Feedback:** a gap or ambiguity was identified from the artifact.
- **Next exposure:** a retry or concept recall has a date.

If one is missing, the block is not finished.
