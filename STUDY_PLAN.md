# Eight-week system design interview plan

This is an intensive plan for roughly 20 hours per week.
Run it for eight weeks before deciding that you need more content.
Eight weeks and roughly 20 hours per week are workload choices for this goal, not research-proven optimal doses.

## Operating rules

1. Learn the basic framework and study a worked example when a pattern is genuinely new.
2. Fade that guidance, then attempt comparable problems before opening their answers.
3. Speak during every timed attempt.
4. Finish a simple end-to-end system before adding advanced components.
5. Attach each major decision to a requirement, benefit, cost, and revisit condition.
6. Study only gaps exposed by an attempt once the foundation exists.
7. Start retries after roughly 1, 7, and 21 days, then adapt the spacing from performance.
8. Complete at least one human mock each week beginning in week 2.
9. Keep the repository small enough to review.
10. Start with `./scripts/today` and complete due recall and retries before adding new material.

Do not compensate for a missed day by doubling the next day.
Resume the schedule and preserve the recovery day.

## Anti-passive rule

No reading or video block ends while the source is still open.
Close it and produce one of these before moving on:

- a reconstructed request path;
- a 60-second decision explanation;
- a blank-board diagram;
- a comparable design with one changed requirement.

Use [the active learning protocol](docs/learning-loop.md) whenever a session starts turning into note collection.

## Two-day calibration before paying

Use Hello Interview's free material and Bitly exercise first.
If the vocabulary and framework are entirely new, study the public Bitly walkthrough before the first full attempt, explain each stage in your own words, and then reproduce it from a blank board.
The goal is to fade guidance quickly, not to make a beginner guess without a useful mental model.

### Day 1: foundation and transfer

| Block | Time | Work |
| --- | ---: | --- |
| Create the artifact | 5 min | Run `./scripts/new-session bitly 1 foundation` |
| Predict | 5 min | State the likely requirements and difficult decisions before studying |
| Framework and worked example | 25 min | Use one source and pause to predict each major decision |
| Closed-source reconstruction | 15 min | Reproduce the stages, request path, state, and decisions from memory |
| Explain-back | 5 min | Name the requirement, benefit, cost, and revisit condition for each major decision |
| Break | 10 min | Leave the desk |
| Comparable transfer | 30 min | Design Pastebin or change one important Bitly requirement with the source closed |
| Self-review | 25 min | Mark missing and unclear areas before reopening the answer |
| Targeted repair | 40 min | Study only the two largest gaps |
| Closed-source redo | 20 min | Redo the weakest section aloud |
| Recall scheduling | 10 min | Create at most three prompts and log the first recall result |

### Day 2: feedback and redesign

| Block | Time | Work |
| --- | ---: | --- |
| Route and cold recall | 20 min | Run `scripts/today`, then rebuild the framework without notes |
| Guided practice | 45 min | Complete the free Bitly guided exercise |
| Feedback extraction | 25 min | Record only missing and unclear items |
| Break | 10 min | Leave the desk |
| Targeted study | 45 min | Repair the two highest-impact gaps |
| Full redesign | 35 min | Start from a blank board with no hints |
| Playback and score | 30 min | Count communication misses and apply the rubric |
| Summary | 10 min | Give a three-minute spoken summary and schedule problem and concept retries |

Consider paying for Hello Interview only if you completed both days and the guided format made you produce more than you consumed.
Do not buy access to create motivation.
Buy it only after the free workflow proves useful.

## The daily session

### Baseline: 3 hours 10 minutes

| Block | Time | Purpose |
| --- | ---: | --- |
| Route and cold retrieval | 20 min | Run `scripts/today`, then recall the framework, a due problem, or a due concept |
| Timed design | 45 min | Blank board, narration, no hints |
| Break | 10 min | Reset |
| Feedback | 30 min | Rubric, human or platform feedback, gap selection |
| Targeted study | 30 min | Only the one or two exposed gaps |
| Break | 10 min | Reset |
| Repair or spaced retry | 30 min | Redesign a weak section or due problem |
| Explain-back | 10 min | Short explanation without notes |
| Score and schedule | 5 min | Log the score, next problem attempt, and concept recall result |

### Stretch: 3 hours 55 minutes

Add one 45-minute block for a due full retry, human practice, or a focused concept lab.
Do not use the extra block to watch unrelated videos.

## Weekly rhythm

### Monday: new problem A

- Cold framework retrieval.
- Full independent attempt.
- Initial self-review.
- Targeted study and weak-section repair.

### Tuesday: consolidate problem A

- Redesign the full system from a blank board.
- Compare against feedback only after finishing.
- Write or update at most one compact concept note.
- Practice a five-minute explanation of the hardest tradeoff.

### Wednesday: new problem B

Repeat Monday with a different system pattern.

### Thursday: consolidate problem B

Repeat Tuesday.

### Friday: transfer

- Draw a random or unseen prompt.
- Run a strict 45-minute interview simulation.
- Let an AI or peer challenge two decisions after the design.
- Repair the lowest rubric category.

### Saturday: human mock and review

- Complete one 45-minute human mock.
- Receive feedback only after the timer.
- Redo the most important 15 minutes.
- Complete [templates/weekly-review.md](templates/weekly-review.md).
- Choose next week's two problems based on weakness, not preference.

### Sunday: recovery

Take the day off.
If an interview is close, spend no more than 20 minutes scheduling due retries and the next mock.

## Eight-week problem ladder

The named problems are suggestions from Hello Interview's current problem library.
If a target company emphasizes a different domain, replace the second problem of a week while preserving the pattern being trained.

| Week | Focus | Primary problems | Success condition |
| ---: | --- | --- | --- |
| 1 | Delivery framework and simple read/write paths | Bitly, Dropbox | Complete every framework stage without notes |
| 2 | Storage, caching, partitioning, rate limits | Yelp, Rate Limiter | Explain data model, cache policy, and partition key |
| 3 | Feeds and asymmetric workloads | Instagram, FB News Feed | Defend fan-out and hot-user decisions |
| 4 | Real-time delivery and collaboration | WhatsApp, Google Docs | Explain connection state, ordering, and recovery |
| 5 | Contention, inventory, and correctness | Ticketmaster, Online Auction | State consistency guarantees and prevent double allocation |
| 6 | Async work, streams, and observability | Job Scheduler, Metrics Monitoring | Explain retries, idempotency, backpressure, and failure handling |
| 7 | Search, aggregation, and long-running work | Web Crawler, YouTube Top K | Choose partitioning and aggregation strategies from requirements |
| 8 | Interview simulation and gap repair | Four unseen or target-company prompts | Meet the readiness target on three consecutive mocks |

Use additional prompts such as Distributed Cache, Payment System, Price Tracking Service, or ChatGPT only when they address an observed weakness.
More completed walkthroughs are not automatically more progress.

Use [docs/topic-map.md](docs/topic-map.md) to locate a missing decision skill and [prompts/catalog.csv](prompts/catalog.csv) to choose a comparable problem.
The catalog's challenge column changes a requirement on retries so the task cannot be completed by reproducing a memorized diagram.

## Spaced retry schedule

Every new problem starts with four planned passes:

| Pass | Timing | Rules |
| --- | --- | --- |
| Attempt 1 | Day 0 | 45 minutes, no hints, full narration |
| Attempt 2 | Day 1 | 25-35 minutes, blank board, focus on corrected reasoning |
| Attempt 3 | Day 7 | 20-30 minutes, no notes, different scale or requirement |
| Attempt 4 | Day 21 | Full mock conditions with challenges |

If a retry scores below the previous attempt, diagnose the exact failure and schedule another retry in 2-3 days.
Do not reread the entire solution.

The 1/7/21-day cadence is a simple starting heuristic.
Research supports distributing practice over time, but it does not establish these exact intervals as optimal for system design interviews.
Move a retry sooner when recall is failing and farther out when the design is fluent.

## Concept repair

Create a concept note only when a practice attempt exposes a gap.
Use [concepts/_template.md](concepts/_template.md) and keep it to one screen when possible.

A concept is usable when you can explain:

- the requirement that triggers it;
- the simplest default;
- one important tradeoff;
- one failure mode;
- when you would choose something else.

After a closed-source explanation, log `miss`, `hard`, `good`, or `easy` with `scripts/log-recall`.
The concept becomes usable only after it can be applied in two different systems, not after the note is written.

## Human practice

Start in week 2 even if you do not feel ready.
Send the interviewer [docs/mock-interview-guide.md](docs/mock-interview-guide.md) before the session.

Rotate among three mock styles:

- supportive mock for structure;
- skeptical mock that challenges reasonable choices;
- silent mock that forces you to drive.

The interviewer should not teach during the design.
Feedback comes after the timer.

## Adaptation rules

### If the plan feels too easy

Do not add more reading.
Reduce hints, use unseen prompts, shorten the design to 40 minutes, or add requirement changes midway.

### If the plan feels too hard

Keep the same hours but reduce novelty.
Use one new problem per week and spend the remaining sessions on retries and concept repair.

### If you miss more than two planned sessions in a week

Repeat the week.
Do not skip foundational patterns to preserve the calendar date.

### If an interview is less than two weeks away

Stop adding new concepts after the first week.
Use the final week for mocks, targeted repair, and sleep.

## Graduation criteria

The rubric and threshold below are internal consistency tools, not validated predictors of an offer.
Use human interview feedback and real interview outcomes to recalibrate them.

Finish the plan when all of these are true:

- three consecutive mock scores are at least 14/18;
- no category is below 2;
- the end-to-end system is visible by minute 25;
- at least 80% of major decisions include a requirement and cost;
- every diagram component is explained;
- you can give a three-minute summary without notes;
- you remain structured when two decisions are challenged.

If the criteria are not met after week 8, repeat only the weakest two-week slice.
Do not restart the whole curriculum.
