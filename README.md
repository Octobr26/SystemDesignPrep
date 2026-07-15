# SystemDesignPrep

An active system design interview practice repo.

The goal is not to collect architecture notes.
The goal is to design complete systems, explain decisions out loud, receive feedback, and redesign from memory until the process is automatic.

## The training loop

After learning the basic framework and seeing a worked example, every practice problem follows the same order:

1. Attempt the design without hints.
2. Explain it aloud while the timer is running.
3. Review feedback and study only the gaps the attempt exposed.
4. Redesign the weak sections immediately.
5. Use 1, 7, and 21 days as a starting retry schedule, then adapt it from recall.
6. Practice with a human interviewer every week.

Reference material stays closed during an independent attempt, but beginners should not be forced into blind discovery before they have learned the basic framework.

## Start here

Read [STUDY_PLAN.md](STUDY_PLAN.md), then complete the two-day Hello Interview calibration before buying anything.

Create the first practice file:

```sh
./scripts/new-session bitly 1 independent
```

Use a blank whiteboard or [Excalidraw](https://excalidraw.com/), start a 45-minute timer, and record your explanation locally.
Recordings and private notes are ignored by Git.

After the timer:

- review the attempt with the [rubric](docs/rubric.md);
- add one row to [progress/scorecard.csv](progress/scorecard.csv);
- schedule the retry before ending the session;
- keep no more than five takeaways.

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
progress/     Scores and weekly reviews
sessions/     One compact file per attempt
templates/    Practice and review templates
scripts/      Small workflow helpers
```

A session should contain your own requirements, decisions, diagram link or export, feedback, and retry plan.
It should not contain a copied model answer or a transcript of a course.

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

## Content and privacy

This is an independent personal study project and is not affiliated with Hello Interview or any company named in practice prompts.

The repo links to third-party material but does not redistribute paid lessons, proprietary prompts, diagrams, answer keys, videos, or solution text.
Write original notes in your own words and keep recordings, interview details, company-confidential information, and personal feedback in ignored local folders.

## Why this structure

Hello Interview explicitly recommends attempting a problem before opening its answer and practicing aloud with a peer.
Learning research supports practice testing, distributed practice, feedback, and using worked examples with gradually reduced guidance for novices.
The short artifacts, delayed retries, feedback, and progressively less guided mocks in this repo are designed around those behaviors, not around maximizing pages read.

See [docs/evidence.md](docs/evidence.md) for the evidence audit and its limits, and [docs/resources.md](docs/resources.md) for the deliberately small source list.
