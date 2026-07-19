# SystemDesignPrep

An active system design interview practice repo.

The goal is not to collect architecture notes.
The goal is to design complete systems, explain decisions out loud, receive feedback, and redesign from memory until the process is automatic.

## The training loop

The repository separates learning a new mental model from testing an existing one.
Choose the mode from what you can currently do:

| If you can... | Use |
| --- | --- |
| Not yet explain the concept or recognize its trigger | `foundation` |
| Recognize it but still need small prompts to apply it | `guided` |
| Begin and make decisions without notes | `independent` |
| Rebuild a previously attempted problem | `retry` |
| Practice under realistic interviewer control | `mock` |

Every mode ends in the same evidence loop:

1. recall with the source closed;
2. apply the idea to a concrete design;
3. obtain feedback from the artifact and explanation;
4. repair the weak section;
5. schedule the next recall or retry.

See [the active learning protocol](docs/learning-loop.md) for the exact foundation and independent workflows.

## Start here

Read [the active learning protocol](docs/learning-loop.md) and [STUDY_PLAN.md](STUDY_PLAN.md), then complete the two-day calibration before buying anything.

Ask the repo what is due:

```sh
./scripts/today
```

With no scored attempts, begin by learning the delivery framework through one worked example:

```sh
./scripts/new-session bitly 1 foundation
```

The foundation template requires prediction, a time-boxed worked example, closed-source reconstruction, and a comparable transfer attempt.
After that foundation exists, use a blank whiteboard or [Excalidraw](https://excalidraw.com/), start a 45-minute timer, and record independent explanations locally.
Recordings and private notes are ignored by Git.

After each session:

- add one row to [progress/scorecard.csv](progress/scorecard.csv), leaving rubric fields blank for foundation and guided work;
- score timed independent, retry, and mock attempts with the [rubric](docs/rubric.md);
- create at most one compact concept note when a decision gap appears;
- log closed-source concept recall with `scripts/log-recall`;
- schedule the retry before ending the session;
- keep no more than five takeaways.

## Daily routing

`scripts/today` reads actual practice evidence and prints:

1. concepts due for recall;
2. problems due for a blank-board retry;
3. the weakest rubric category across the five most recent scored attempts;
4. the next unseen prompt in the catalog.

Complete due recall and retries before adding a new prompt.
This makes the schedule respond to forgetting and performance instead of rewarding pages read.

## Weekly rhythm

| Day | Main work |
| --- | --- |
| Monday | New problem A, independent first |
| Tuesday | Feedback, targeted concept repair, problem A retry |
| Wednesday | New problem B, independent first |
| Thursday | Feedback, targeted concept repair, problem B retry |
| Friday | Timed mixed or unseen problem |
| Saturday | Human mock, repair, weekly review |
| Sunday | Rest, or 20 minutes of optional scheduling only |

The baseline session is 3 hours 10 minutes.
The stretch version is 3 hours 55 minutes.
See [STUDY_PLAN.md](STUDY_PLAN.md) for the exact blocks and eight-week curriculum.

## What belongs in this repo

```text
concepts/     Small notes created only after a practice gap appears
docs/         Framework, rubric, mock guide, and bounded resources
progress/     Scores, recall history, and weekly reviews
prompts/      Solution-free prompt catalog and retry variations
references/   Bounded entry points opened only for a written gap
sessions/     One compact file per attempt
templates/    Practice and review templates
scripts/      Small workflow helpers
```

A session should contain your own requirements, decisions, diagram link or export, feedback, and retry plan.
It should not contain a copied model answer or a transcript of a course.

Use the [decision map](docs/topic-map.md) to check breadth and the [prompt catalog](prompts/README.md) to practice transfer.
Neither is a completion checklist.

## Readiness target

Use the following as an operational readiness target, not as a scientifically validated hiring predictor.
Across three consecutive human or realistic mocks, aim to:

- finish a complete design in 45 minutes;
- score at least 14/18 with no rubric category below 2;
- tie major decisions to a requirement and name their cost;
- explain every box and important arrow;
- recover after a challenge without losing the structure;
- finish with a concise summary of the request path, bottleneck, and largest risk.

## Hello Interview

[Hello Interview's preparation guide](https://www.hellointerview.com/learn/system-design/in-a-hurry/how-to-prepare) recommends a repeatable framework, attempting questions before reading answer keys, and peer mocks.
Its current [Guided Practice](https://www.hellointerview.com/practice/overview) mirrors requirements, entities, APIs, high-level design, and deep dives, and offers Bitly as the free system design exercise.

That makes it a good primary practice platform for this plan, but it is not the plan itself.
The habit being trained is independent generation under pressure.

Complete the free calibration in [STUDY_PLAN.md](STUDY_PLAN.md) before deciding whether Premium is useful for you.
Check the [official pricing page](https://www.hellointerview.com/premium) when you are ready because offers and prices can change.

## System Design Primer

The [System Design Primer](https://github.com/donnemartin/system-design-primer) provides broad topic coverage, diagrams, an interview approach, and worked examples.
This repo uses it as a map and targeted repair library rather than copying its encyclopedia structure.

Open a worked solution only in `foundation` mode or after completing an independent attempt.
Then close it and redesign from memory with a changed requirement.
See [references/README.md](references/README.md) for bounded entry points.

## Content and privacy

This is an independent personal study project and is not affiliated with Hello Interview or any company named in practice prompts.

The repo links to third-party material but does not redistribute paid lessons, proprietary prompts, diagrams, answer keys, videos, or solution text.
Write original notes in your own words and keep recordings, interview details, company-confidential information, and personal feedback in ignored local folders.

## Why this structure

Hello Interview explicitly recommends attempting a problem before opening its answer and practicing aloud with a peer.
Learning research supports practice testing, distributed practice, feedback, and using worked examples with gradually reduced guidance for novices.
The short artifacts, delayed retries, feedback, and progressively less guided mocks in this repo are designed around those behaviors, not around maximizing pages read.

See [docs/evidence.md](docs/evidence.md) for the evidence audit and its limits, and [docs/resources.md](docs/resources.md) for the deliberately small source list.
